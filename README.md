# Master-check

**What it is:** a small static web app, the "Platform Admin" dashboard, for the operator of a multi-tenant platform (a dark, monospace-styled site). **What it does:** after a Supabase sign-in it lets a platform admin see every tenant and what apps and connectors each has installed. The admin can browse and edit each tenant's directory listing, and add or retire entries in the platform-wide Apps and Connectors catalogs. **Status:** working front end, small (15 files, about 700 lines, no build step). It needs a backend (`api-layer-unified`, `/api/admin/*`) that is not in this repo, and `js/config.js` ships blank. All 5 commits are from 2026-08-30; nothing has changed since.

## Where it fits

It is the admin half of a pair with `check-user-` (the tenant dashboard). The two are deliberately kept as separate code bases. Both talk to the same Supabase project and to `api-layer-unified`. It is not part of the NODE / Ghost box stack (no approvals, Paperclip, SMS or phone). It belongs to the earlier "Check / CyberCheck" web-platform line, and the Directory tab is described as a "Chamber-of-Commerce white-label surface" whose card layout was adapted from `gcr-unified`'s `GCRCard.jsx`. Several helpers were ported from `Admin-dashboard-main` (React) into plain JS.

## How it works

1. `index.html` loads supabase-js 2.45.4 from the jsDelivr CDN, then the scripts in order: `config.js`, `auth.js`, `api.js`, `render-value.js`, `extracted/*`, the four panels, and `dashboard.js`.
2. `js/auth.js` stops with a "js/config.js is not filled in" message if the Supabase URL or anon key is empty. Otherwise it creates the Supabase client and exposes `currentSession()`, `signIn(email, password)` (password login) and `signOut()`.
3. `js/dashboard.js` `boot()` shows a login box if there is no session, or the shell if there is. There is no signup form. The shell has a header with a sign-out button and a nav built from the `PANELS` map. Each panel renders inside a try/catch, so one failing panel shows an error box instead of breaking the page.
4. `js/api.js` `adminApi(path, options)` calls `API_BASE + path` with the session's `Authorization: Bearer <access_token>` and throws on non-2xx.
5. The panels:
   - **tenants** (`tenants-panel.js`): `GET /api/admin/tenants`, a table of slug, created date, app pills and connector pills (`id (status)`).
   - **directory** (`directory-panel.js`): `GET /api/admin/directory`, a card grid (photo with an emoji fallback, category badge, name, address, description). Edit opens a form built by `schema-form.js` (category, description, address, phone, email, hours, photo URL; email gets a basic "@" check). Save sends `PATCH /api/admin/directory/:tenant_id` with only the changed fields.
   - **apps catalog** (`apps-catalog-panel.js`): `GET/POST /api/admin/apps-catalog`, `DELETE /api/admin/apps-catalog/:id` ("Retire", after a confirm dialog).
   - **connectors catalog** (`connectors-catalog-panel.js`): same, on `/api/admin/connectors-catalog`, with an optional `composio_app` key on add.
6. Authorization is server-side only: per the README and code comments, `api-layer-unified`'s `middleware/adminAuth.js` checks a `platform_admins` table (a tenant token gets 403). That code is not in this repo, so I did not verify it.

## What's inside

| Path | Contents |
|---|---|
| `index.html` | Page shell and all CSS (dark theme, cards, tables, pills); script loading order |
| `js/config.js` | `window.PLATFORM_CONFIG` with `SUPABASE_URL`, `SUPABASE_ANON_KEY` (both empty) and `API_BASE` (default `http://localhost:4000`) |
| `js/auth.js` | Supabase client, sign in/out, session lookup |
| `js/api.js` | `adminApi()` fetch wrapper with bearer token |
| `js/dashboard.js` | Login screen, app shell, tab navigation, per-panel error isolation |
| `js/tenants-panel.js` | Cross-tenant table |
| `js/directory-panel.js` | Directory card grid and edit form (`DIRECTORY_FIELDS`) |
| `js/apps-catalog-panel.js`, `js/connectors-catalog-panel.js` | Catalog CRUD screens, kept as two files on purpose |
| `js/render-value.js` | `renderValue()`: shape-based display (URL to link or thumbnail, boolean to Yes/No, arrays joined, objects as JSON). Ported from `Admin-dashboard-main`'s `BusinessProfile.jsx` |
| `js/extracted/toast.js` | `showToast()` and `showErrorToast()`, auto-dismissing notifications (from `Admin-dashboard-main` `Toast.jsx`) |
| `js/extracted/confirm-modal.js` | `confirmAction(message)`, a promise-based confirm dialog |
| `js/extracted/schema-form.js` | Field-descriptor form helpers: `buildInitial`, `validateFields`, `collectChangedValues`, `renderFieldHtml`, `readFormValues`, `registerControl` |
| `js/extracted/README.md` | Table of what was extracted from where, and that all three are wired in |

## Run / deploy

No build, tests or package manifest. Fill in `js/config.js` (`SUPABASE_URL`, `SUPABASE_ANON_KEY`, `API_BASE`), serve the folder with any static server (for example `python3 -m http.server`) and open `index.html`. To get an admin: create the user in Supabase Auth directly, then insert their user id into `platform_admins` once. There is no deploy config (no Dockerfile, Vercel or workflow). The API is expected at port 4000 by default.

## Last month

No commits since 2026-11-07. The whole history is 5 commits on 2026-08-30, all authored by "Claude":
- Initial admin dashboard: separate Supabase Auth login, cross-tenant view, independent apps and connectors catalog managers.
- Port of the value-rendering logic from `Admin-dashboard-main`.
- Directory panel (card grid adapted from `gcr-unified`).
- Toast and confirm-modal added (replacing two `alert()` calls and adding a confirm before retiring a catalog entry).
- Schema-driven form generator wired into the directory edit form, sending only changed fields.

Other branches on the remote: `docs/product-readme` and `claude/repo-code-analysis-y4n1k7` (not inspected).

## Gaps and risks

- The backend (`api-layer-unified`), the `platform_admins`, `tenant_profiles` and catalog tables, and `check-user-` are all outside this repo.
- Most panels build HTML with template strings and insert tenant-supplied values (names, descriptions, addresses, photo URLs, catalog fields) without escaping, so stored script content in a listing could run in an admin's session (XSS risk). Only `schema-form.js` escapes.
- Catalog IDs go straight into URL paths without encoding.
- The "Retire" action calls `DELETE`; the UI text says installs are kept, which depends on the backend.
- `API_BASE` defaults to localhost, and supabase-js comes from a CDN without a subresource hash.
- No tests. No committed secrets seen (config values are empty).
