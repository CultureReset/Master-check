# master-check

Static admin page for the platform owner: tenants, public directory listings, and the app and connector catalogs.

## What it is

A small browser dashboard for the person who runs the whole platform. After signing in it shows every business (tenant) and what apps they installed, lets the admin edit each tenant's public directory listing, and manages the platform-wide catalogs of apps and connectors. It is only the screen: the data and the rules live in a separate backend called `api-layer-unified`, which is not in this repo.

## How it works

- No build step. `index.html` loads `supabase-js` from jsdelivr and then the scripts in `js/` (about 640 lines in 15 files).
- `js/config.js` defines `window.PLATFORM_CONFIG` with `SUPABASE_URL`, `SUPABASE_ANON_KEY` and `API_BASE` (default `http://localhost:4000`). The committed file leaves the Supabase values blank.
- `js/auth.js`: Supabase Auth email and password sign-in. It stops with an error message if `config.js` is not filled in.
- `js/api.js`: `adminApi()` sends the session token as a Bearer header to `API_BASE`.
- Panels and the routes they call: `tenants-panel.js` (`/api/admin/tenants`), `directory-panel.js` (`/api/admin/directory`, PATCH `/:tenant_id`), `apps-catalog-panel.js` (`/api/admin/apps-catalog`), `connectors-catalog-panel.js` (`/api/admin/connectors-catalog`). `dashboard.js` ties the tabs together.
- `js/extracted/` holds a toast, a confirm dialog and a schema-driven form (`schema-form.js`), copied from other repos as `js/extracted/README.md` explains.
- Per the earlier README, admin rights are decided on the server by a `platform_admins` table. That check is in the backend and could not be verified from this repo.

## Run it

```sh
python3 -m http.server 8000    # then open http://localhost:8000/
```

Before it works, fill in `js/config.js` (same Supabase project as the backend), run `api-layer-unified` at `API_BASE`, create a Supabase Auth user, and add that user to `platform_admins`. Settings live in `js/config.js` (`SUPABASE_URL`, `SUPABASE_ANON_KEY`, `API_BASE`); there are no environment variables.

## Status

Stalled: a tidy, small, unconfigured admin front end for a backend that is not in this repo, with nothing deployed or wired up here.

## Where it fits

```mermaid
flowchart LR
  A[Platform admin] --> M[master-check static page]
  M -->|sign in| SB[(Supabase Auth)]
  M -->|Bearer token, /api/admin/*| L[api-layer-unified, localhost:4000 by default]
  L --> T[tenants, directory, apps and connectors catalogs]
```

## Related repos

- `api-layer-unified`: the backend this page talks to.
- `check-user-`: the separate tenant dashboard; the two share no files.
- `gcr-unified`: the directory card layout was adapted from its `GCRCard.jsx`.
