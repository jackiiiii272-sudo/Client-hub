RFS CLIENT HUB V1.8 — SUPABASE MULTI-TAB ACCOUNT BUILD

WHAT CHANGED
- Each tab receives a distinct tab ID and Supabase Auth storageKey.
- Auth sessions and Supabase auth broadcasts are isolated per tab.
- The "Remember this tab" choice stores that tab's session in its own namespaced localStorage entry; when unchecked, it uses that tab's sessionStorage.
- CRM browser cache is namespaced by Supabase user ID. The original legacy key `rfs-client-hub-v1` is retained for the existing one-time migration flow.
- Existing CRM features and Supabase tables are retained. No database schema migration is required for this frontend change.

DEPLOY
1. Keep a backup of the currently deployed site and export any important CRM data.
2. Extract this ZIP and upload/replace index.html, manifest.webmanifest and sw.js together in the same GitHub Pages folder.
3. Commit and wait for GitHub Pages deployment to finish.
4. Open the site in a fresh Chrome tab. Sign in as User A.
5. Open the same site in a second fresh tab. Sign in as User B.
6. Test with fictional records: create a test client in Tab A and confirm it does not appear in Tab B. Then sign out in Tab A and confirm Tab B remains signed in.

IMPORTANT
- Each account must already exist in Supabase Auth and have an active `profiles` row plus its own `user_workspaces` row. Existing RLS policies must remain enabled.
- This change isolates different accounts across tabs. Two tabs signed into the SAME user still edit the same cloud workspace; concurrent edits to that same user's JSON workspace can still overwrite each other.
- Use "Remember this tab" separately in each tab. For strongest temporary isolation, uncheck it. The browser stores remembered sessions under tab-specific keys; closing and reopening a completely new tab creates a new tab identity and may require signing in again.
- Do not clear browser site data until all local/unsynced data has been backed up.
- Only the Supabase publishable key is included. Never add a service_role/secret key to this frontend.
- Test with fictional data before production use. This is a code-level update, not a substitute for a full security/privacy review.
