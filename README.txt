JASA DRIVER WARU — starter web app

Files:
- index.html: public booking form + admin sign-in/dashboard.

Important:
1. This is a starter build, not yet deployed.
2. Supabase URL and publishable key are configured in index.html. Publishable keys are intended for browser use; never add a secret/service_role key.
3. Before public launch, review Supabase RLS policies and add robust booking validation, date conflict prevention, and admin-only authorization. The current prototype does not prevent two pending/confirmed bookings from overlapping.
4. Admin sign-in requires the Supabase Auth user to have a password set and email confirmed.
5. Host this file on a static web host with HTTPS. Do not share the database password.
