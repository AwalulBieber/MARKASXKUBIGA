# Supabase setup — MARKAS × KUBIGA KOPI

Project ref: `qxqihwbwbakseslwexkr`

## Frontend environment variables

Add these to the Vercel project (Production, Preview, and Development):

- `VITE_SUPABASE_URL=https://qxqihwbwbakseslwexkr.supabase.co`
- `VITE_SUPABASE_ANON_KEY=<Supabase publishable key>`

Use the publishable key from Supabase → Project Settings → API Keys. Never put a `service_role` or secret key in frontend environment variables.

## Username login

The app displays username + password. Supabase Auth internally uses a non-routable alias:
`<lowercase-username>@login.markas-kubiga.invalid`.

Usernames are stored in `public.profiles.username` and are unique case-insensitively. Allowed format: 3–32 characters using letters, numbers, dots, underscores, or hyphens. The app does not ask staff for a real email address.

## Create the first Owner account

The first account must be created once in Supabase Dashboard because Auth user creation requires a privileged server-side operation. Do not put a service-role/secret key in the browser or repository.

1. Open Supabase → Authentication → Users → Add user.
2. Email (internal alias): `admin@login.markas-kubiga.invalid`
3. Password: use the Owner password supplied by the owner, then change it to a strong unique password before production.
4. In User Metadata, set:
   ```json
   { "username": "Admin", "display_name": "Admin" }
   ```
5. After creating the user, run this SQL in SQL Editor to grant Owner access:
   ```sql
   update public.profiles
   set role = 'owner', display_name = 'Admin', username = 'admin'
   where id = (
     select id from auth.users
     where lower(email) = 'admin@login.markas-kubiga.invalid'
   );
   ```
6. Sign in using username `Admin` and the password set in step 3.

New users created through Supabase Auth automatically receive the `barista` role. Never allow users to select their own role in the login screen.

## Create Barista accounts

For now, create Barista users in Supabase → Authentication → Users. Use the same internal alias pattern, e.g. `barista01@login.markas-kubiga.invalid`, and set User Metadata:
`{"username":"barista01","display_name":"Barista 01"}`.
The auth trigger creates their profile with the `barista` role. Never promote them to Owner unless intentionally granting full access.

## Current implementation

- Username/password login with a unique username (case-insensitive).
- Supabase Auth retains password hashing and persistent sessions; no real email is collected from staff.
- Role is loaded from `public.profiles`; it is not selected by the user.
- POS reads active products from the database.
- Checkout writes transaction headers and line items.
- Owner-only product management, dashboard, and report views.
- Barista sees the cashier and transaction history only.

Account creation from inside the Owner dashboard, stock decrementing, printable receipt layout, and expanded date-range reports remain follow-up work.
