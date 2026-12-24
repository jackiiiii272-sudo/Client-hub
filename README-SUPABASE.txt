RFS CLIENT HUB V1.8 — SUPABASE CONNECTION BUILD

Includes the original V1.8 Calendar app with a Supabase email/password sign-in layer and per-user cloud workspace sync. Existing localStorage data remains in the browser until the user explicitly chooses to migrate it.

CONFIGURATION
- Supabase project URL and Publishable Key are configured in index.html.
- Uses Supabase Auth email/password sign-in. Public signup is intentionally not exposed; accounts must be provisioned/invited separately.
- Requires the RFS database tables and RLS policies to have been installed in Supabase SQL Editor.
- Each account reads/writes only its own public.user_workspaces row.

FIRST LOGIN
1. Deploy index.html, manifest.webmanifest and sw.js together to the same HTTPS hosting location.
2. Sign in with an account already created in Supabase Auth.
3. The app checks public.profiles.status. Suspended or missing profiles cannot enter the CRM.
4. On first login, choose to migrate this browser's existing local CRM to the account, or start empty. The original local backup remains in localStorage.

IMPORTANT
- This is an initial connection build, not the completed invitation-management platform. Invitation links/codes, owner administration, secure suspension controls, password recovery and production hardening are still pending.
- Never put a Supabase Secret/service_role key in this frontend. Only the Publishable Key is used.
- Do not use real customer sensitive/medical/identity data until the complete system receives a security and privacy review.
- Test with fictional records first.
