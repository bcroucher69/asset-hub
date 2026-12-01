# Centralized Asset Hub

A team asset and knowledge platform: websites and links (with every environment of a project grouped under one asset), documents and design files stored in Google Drive, meeting notes with action items, personal workspaces, full change history, and role-based security enforced by the database.

```
centralized-asset-hub/
├── centralized-asset-hub.html            The complete frontend (single file)
├── database/
│   ├── 01_schema.sql                     Tables, indexes, triggers, RPCs, RLS policies, initial projects/categories
│   └── 02_demo_seed.sql                  Optional, clearly labelled demonstration data
├── supabase/
│   ├── config.toml                       Function config (JWT verification handled in code)
│   └── functions/google-drive/index.ts   Edge Function: Google OAuth, Drive uploads/downloads, note sync
├── README.md                             This file
└── TESTING.md                            Test checklist and record of automated verification
```

---

## 1. Architecture

```
Browser (GitHub Pages)                     Supabase                                 Google
┌─────────────────────────┐   HTTPS   ┌───────────────────────────────┐   HTTPS   ┌────────────────────┐
│ centralized-asset-hub   │──────────▶│ Auth (email + password)       │           │ OAuth 2.0          │
│ .html                   │  anon key │ PostgREST API ─▶ PostgreSQL   │           │ Drive API v3       │
│  • HTML/CSS/vanilla JS  │  + user   │   • RLS on every table        │           │  team account      │
│  • supabase-js          │    JWT    │   • triggers: history, audit, │           │  personal accounts │
│  • Lucide, DOMPurify    │           │     notifications             │           └─────────▲──────────┘
│                         │──────────▶│ Realtime (notifications,      │                     │
│                         │           │   live list refresh)          │                     │
│                         │──────────▶│ Edge Function google-drive ───┼─────────────────────┘
└─────────────────────────┘           │   holds Google tokens         │  refresh tokens never
                                      └───────────────────────────────┘  leave this function
```

What lives where:

- **PostgreSQL** holds all structured data: assets, links, versions, file *metadata*, meeting notes, action items, activity logs, notifications, favorites. No file contents are stored in the database.
- **Google Drive** holds file contents and one Google Doc per meeting note. Drive is never used as a database.
- **The browser** holds only the Supabase project URL, the anon/publishable key and the signed-in user's session. Every permission is enforced in the database, so a modified frontend gains nothing.
- **The Edge Function** is the only component that sees Google credentials. Refresh tokens are AES-GCM encrypted before they are stored in `drive_credentials`, a table the browser has no privileges on.

### Database relationships

| Table | Purpose | Key relationships |
|---|---|---|
| `profiles` | One row per user; status `pending` / `active` / `disabled` | 1:1 with `auth.users` (cascade) |
| `user_roles` | `admin` / `member` / `viewer` | 1:1 with `profiles` |
| `websites` | Projects (Plum POS, Altametrics…) with colour, logo, Drive folder | Assets reference it (`ON DELETE RESTRICT`: archive instead) |
| `categories` | Team categories (`owner_id` null) or personal ones | Assets reference it (`SET NULL`) |
| `assets` | One resource; `is_personal` + `visibility` decide who sees it | → websites, categories, profiles |
| `asset_urls` | Many links per asset (production, QA, admin, design…) | → assets (cascade) |
| `asset_versions` | Append-only history of every asset and URL change | → assets, → asset_urls (`SET NULL`) |
| `asset_attachments` | File metadata + Drive file id, for an asset **or** a meeting note | → assets / meeting_notes (cascade), → drive connection |
| `meeting_notes` | Structured note + sync status of its Google Doc | → websites, profiles |
| `meeting_action_items` | Tasks with assignee, due date, priority, status | → meeting_notes (cascade), → profiles |
| `activity_logs` | Append-only audit trail with server timestamps | Soft references (survive deletions) |
| `notifications` | Per-user in-app notifications | → profiles |
| `user_favorites`, `recently_viewed` | Per-user favorites, pins, view counts | → profiles, → assets |
| `google_drive_connections` | Safe metadata: account email, status, folder ids | One team row, one per user |
| `drive_credentials`, `oauth_states` | **Secrets.** Encrypted tokens, OAuth state + PKCE verifier | No API access at all |
| `sync_logs` | Every Drive upload/sync outcome | → profiles |
| `app_settings` | Admin settings (retention days) | |

### Permissions

| Action | Administrator | Team member | Read-only |
|---|---|---|---|
| View team assets, notes, files | ✓ | ✓ | ✓ |
| Add / edit team assets and links | ✓ | ✓ (not locked assets they didn't create) | — |
| Upload / remove team files | ✓ | ✓ | — |
| Create / edit team meeting notes | ✓ | ✓ | — |
| Change status of own action items | ✓ | ✓ | — |
| Personal workspace (private assets, notes, categories, own Drive) | ✓ | ✓ | ✓ |
| Archive / restore team items | ✓ | ✓ | — |
| Permanently delete archived team items (after retention) | ✓ | — | — |
| Projects, team categories, lock assets | ✓ | — | — |
| Approve users, change roles, connect team Drive, share team folder | ✓ | — | — |
| See another user's private items | — | — | — |

Further rules: nobody can change their own role or status, and the last active administrator cannot be demoted. Version history and activity logs cannot be edited or deleted through the API. A personal asset shared with the team stays editable only by its owner.

---

## 2. Supabase setup

1. Create a project at supabase.com (free plan). Note the **Project URL** and the **anon / publishable key** (Project Settings → API).
2. **SQL Editor → New query**: paste all of `database/01_schema.sql` and run it. It is safe to run again later.
3. **Authentication → URL Configuration**: set *Site URL* to the address where you will host the app (for example `https://your-org.github.io/asset-hub/`), and add the same address under *Redirect URLs*. Add `http://localhost:5500/` too if you test locally.
4. **Email delivery (important).** Supabase's built-in email sender is for testing only: it is capped at a few messages per hour and only delivers to members of your Supabase organization. Registration confirmations and password resets for your team need **custom SMTP** (Authentication → Emails → SMTP Settings). Providers with free tiers, such as Brevo or Resend, work. Alternatively, turn off *Confirm email* (Authentication → Providers → Email). New accounts still need administrator approval before they see anything, but password-reset emails will still need SMTP.
5. **Create the first administrator:** open the app and register. The first account in an empty database becomes an active administrator; everyone after that is created as a *pending* team member and appears in Settings → Users & roles for approval.
6. Optional: run `database/02_demo_seed.sql` in the SQL Editor to add demonstration assets and meeting notes (labelled *Demo*, `example.com` URLs, no credentials). The bottom of that file shows how to remove them.

---

## 3. Google Drive integration

### 3.1 Google Cloud project

1. In console.cloud.google.com create a project, then **APIs & Services → Library → Google Drive API → Enable**.
2. **OAuth consent screen** (Google Auth Platform → Branding / Audience / Data access):
   - User type **External** (or **Internal** if every team member uses the same Google Workspace organisation; Internal avoids the testing limits below).
   - App name, support email, developer contact.
   - **Scopes**: `openid`, `.../auth/userinfo.email`, and `https://www.googleapis.com/auth/drive.file`. `drive.file` only lets the app see files and folders it created itself; it cannot read anything else in the Drive account.
3. **Credentials → Create credentials → OAuth client ID → Web application.**
   - Authorized redirect URI: `https://<your-project-ref>.supabase.co/functions/v1/google-drive/callback`
   - No JavaScript origins are needed; the browser never talks to Google's token endpoint.
   - Copy the **Client ID** and **Client secret**.

### 3.2 Publishing status: avoid the 7-day disconnect

While an External app is in **Testing**, Google expires its authorizations and refresh tokens **seven days** after consent. The team Drive would then disconnect every week; the app shows *Reconnect needed* when that happens. To avoid it:

- Fill in the Branding page with **real, publicly reachable** pages: a homepage and a privacy policy. Two short pages on the same GitHub Pages site work. Add the domain as an authorized domain (Google may ask you to verify it in Search Console).
- Click **Publish app** (Audience page) to move to **In production**, then reconnect the Drive accounts in the app so new long-lived tokens are issued.

If you stay in Testing, add each Google account that will connect as a *test user* and expect to reconnect weekly.

### 3.3 Deploy the Edge Function

Install the Supabase CLI, then from the folder that contains `supabase/`:

```bash
supabase login
supabase link --project-ref <your-project-ref>

# 32 random bytes for token encryption. Keep this safe: losing it means reconnecting Drive.
openssl rand -base64 32

supabase secrets set \
  GOOGLE_CLIENT_ID="...apps.googleusercontent.com" \
  GOOGLE_CLIENT_SECRET="..." \
  TOKEN_ENCRYPTION_KEY="<output of openssl>" \
  ALLOWED_APP_ORIGINS="https://your-org.github.io,http://localhost:5500" \
  MAX_UPLOAD_MB="10"

supabase functions deploy google-drive --no-verify-jwt
```

`--no-verify-jwt` is required because Google's redirect to `/callback` cannot carry a Supabase token. Every other route verifies the caller's session inside the function, and the callback is protected by a single-use state value plus PKCE. `ALLOWED_APP_ORIGINS` must contain the exact origin (scheme + host, no path) the app is served from. The function refuses to redirect anywhere else.

Supabase provides `SUPABASE_URL` and the project keys to functions automatically. The function uses the legacy `SUPABASE_ANON_KEY` / `SUPABASE_SERVICE_ROLE_KEY` variables when present and otherwise the newer `SUPABASE_PUBLISHABLE_KEYS` / `SUPABASE_SECRET_KEYS`, so no key secrets need to be set by hand.

### 3.4 Team account and folder sharing

1. Create a dedicated Google account for the team, for example `assets.yourteam@gmail.com`. Its free storage (currently 15 GB, shared with that account's Gmail and Photos) holds all team files.
2. Sign in to the app as an administrator → **Settings → Google Drive → Connect Google Drive** (team card) → choose the team account → allow access.
3. The app creates this structure and records every folder id:

```
Centralized Asset Hub/
  Team Repository/<one folder per project>/
  Meeting Notes/<year>/<month>/
```

**How access works.** Everyone with an app account can download team files *through the app*. The Edge Function fetches them with the team account's credentials after checking the user's permissions. Nothing is shared automatically in Google Drive itself, and the app never assumes it is. If people should also open files *directly in Google Drive* (the "Open in Google Drive" button, or Google Docs for meeting notes), share the root folder with their individual Google accounts:

- Settings → Google Drive → **Share the team folder**: enter a Google account email and choose *Can view* (recommended) or *Can edit*. This sends Google's standard sharing email.
- Or share `Centralized Asset Hub` manually from Google Drive while signed in as the team account.

Prefer *Can view*. Editors can rename, move or delete files directly in Drive, outside the app's history. Files that people add to the folders by hand are **not** visible to the app (`drive.file` scope) and are not tracked.

### 3.5 Personal Drives

Each user can connect their own Google account in **Settings → Google Drive → My Google Drive**. Their private files and personal meeting notes go to `Centralized Asset Hub/Personal Repository/{Assets, Documents, Meeting Notes}` in *their* Drive. If a user shares a personal asset with the team, teammates can download its files through the app using the owner's connection; making the asset private again stops that.

### 3.6 Meeting-note synchronisation

Saving a note stores it in Supabase first, then the app asks the Edge Function to write it as a Google Doc in `Meeting Notes/<year>/<month>/`. Later edits update **the same Doc** (moved if the date changes month; recreated if someone deleted it in Drive). If Drive is unavailable, the note is still saved, shows **Sync failed** with the reason and a **Retry sync** button, and the failure is written to `sync_logs` and the activity history, and the user is notified. Edit notes in the app: changes made directly in the Google Doc are overwritten on the next sync.

---

## 4. Frontend configuration and deployment (GitHub Pages)

1. Open `centralized-asset-hub.html` and fill in the `CONFIG` block at the top:

```js
const CONFIG = {
  SUPABASE_URL: 'https://<your-project-ref>.supabase.co',
  SUPABASE_ANON_KEY: '<anon / publishable key>',   // never the service-role or secret key
  DRIVE_FUNCTION: 'google-drive',
  PAGE_SIZE: 24,
  MAX_UPLOAD_MB: 10,                                // keep equal to the function's MAX_UPLOAD_MB
};
```

   If you leave these empty, the app shows a setup screen and stores the two values in that browser only. That is useful for trying it out, but filling in `CONFIG` is simpler for a team.

2. Create a GitHub repository, add the file as **`index.html`** (or keep the name and link to it), commit and push.
3. Repository **Settings → Pages → Build and deployment → Deploy from a branch** → `main` / root → Save. After a minute the site is live at `https://<user-or-org>.github.io/<repo>/`. GitHub Pages serves HTTPS automatically.
4. Make sure that exact address is in Supabase *Site URL / Redirect URLs* (step 2.3) and its origin is in `ALLOWED_APP_ORIGINS` (step 3.3).

Notes: on GitHub's free plan, Pages sites are published from public repositories, so the HTML (including the anon key) is public. That is expected and safe: the anon key grants nothing beyond what RLS allows, and RLS denies everything to signed-out visitors. Never commit the service-role key, Google client secret or encryption key anywhere. For local testing, serve the folder with any static server (for example the VS Code *Live Server* extension on port 5500). Opening the file via `file://` does not work with OAuth redirects.

---

## 5. Free-plan limits and what to expect

Figures are from the Supabase and Google documentation as of December 2026. Check the current pricing pages, as they change.

| Service | Free allowance | What happens at the limit / notes |
|---|---|---|
| Supabase database | 500 MB | Supabase can switch an over-limit free database to read-only. Settings → Data & usage shows the current size. Files do not count (they are in Drive); history and notifications do. |
| Supabase inactivity | Project **pauses after 1 week without activity** | The app stops working until you restore it in the dashboard. Regular team use keeps it awake. |
| Supabase backups | Not included on the free plan | Use Settings → Data & usage → Export regularly (CSV/JSON). |
| Supabase egress | 5 GB / month | File downloads count, because they pass through the Edge Function. |
| Edge Function invocations | 500,000 / month | Each upload, download, sync, connect is one call. |
| Edge Function runtime | 256 MB memory, 2 s CPU time, 150 s duration per request | Why uploads are capped at 10 MB by default. Raise `MAX_UPLOAD_MB` cautiously and test. |
| Realtime | 200 concurrent connections | Each open browser tab is one connection. |
| Auth | 50,000 monthly active users | Not a practical constraint for a team. |
| Supabase built-in email | Testing only (org members, a few per hour) | Configure custom SMTP (section 2.4). |
| Google Drive | 15 GB per free Google account | Shared with Gmail/Photos. Uploads fail with a Drive error when full. |
| Google Drive API | Standard per-user rate limits | Ample for a team; bursts may see occasional retryable errors. |
| Google OAuth (Testing status) | Tokens expire after 7 days | Publish the app (section 3.2). |
| GitHub Pages | 1 GB site, soft 100 GB/month bandwidth | The app is a single file of about 230 KB. |

Cost controls built in: pagination everywhere (24 assets, 20 notes, 30 log rows per page), trigram and composite indexes for search and listings, a single RPC for dashboard counts, no scheduled jobs (deadline reminders are generated when a user signs in), soft refresh of lists on realtime events, file metadata only in Postgres, and an admin button to purge old read notifications.

---

## 6. Security notes

- **RLS on every table**, with no "all authenticated users can do everything" policies. Policies use `(select auth.uid())` and helper functions so they are evaluated once per query.
- **Server-side guards** in triggers prevent forging `owner_id`, `created_by`, archive timestamps (which control retention), sync status, or the `locked` flag.
- **Append-only history:** `asset_versions` and `activity_logs` have no update/delete policies, and a trigger rejects edits even from privileged roles except cascades.
- **Secrets:** Google tokens exist only in the Edge Function and, encrypted, in `drive_credentials` (no privileges for API roles). OAuth uses state + PKCE; redirects only go to `ALLOWED_APP_ORIGINS`.
- **Rich text** in meeting notes is sanitised with DOMPurify on save and on display, and plain-text paste is enforced in the editor. Links open with `noopener noreferrer`, and only `http`, `https` and `mailto` links are allowed.
- **URLs** are validated (`http`/`https` only) in the browser and by a database constraint.
- **Do not store passwords or production credentials** in asset notes. The app is a link and document hub, not a password manager.

---

## 7. Known limitations

- Uploads pass through the Edge Function, so file size is bounded by its memory (default limit 10 MB). Larger files can be placed in Drive manually and linked as a URL.
- Meeting-note edit history is stored in the activity log with each rich-text field's plain text truncated to 2,000 characters per change. Full previous versions of notes are not kept.
- Deadline notifications are created when the assignee signs in, not on a schedule. If you need them on a schedule, call `generate_deadline_notifications` per user from `pg_cron` or a scheduled function.
- Search uses trigram-indexed `ILIKE` across names, descriptions, URLs, tags, file names, note text, participants and action items. That works well into tens of thousands of rows; it is not ranked full-text search.
- Changes made directly in Google Drive (renames, edits to synced Docs) are not reflected back in the app.
- When a user is deleted from Supabase Auth, their private items are deleted with them; team items they created remain.

---

## 8. Verification status

See `TESTING.md` for the full checklist and the automated runs. In short:

- **Tested automatically:** the SQL schema and RLS policies (run on PostgreSQL 16), the frontend (the shipped HTML executed with supabase-js against PostgREST and the real schema, 60 checks), and the Edge Function code (run under a Deno shim against the real database with Google's endpoints mocked, 43 checks).
- **Not yet tested:** a hosted Supabase project, real Google OAuth and Drive, email delivery, realtime over WebSockets, and visual layout in real desktop and mobile browsers. Work through the manual checklist in `TESTING.md` after deploying.
