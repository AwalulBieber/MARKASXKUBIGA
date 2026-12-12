# Supabase setup — MARKAS × KUBIGA KOPI

Project ref: `qxqihwbwbakseslwexkr`

## Frontend environment variables

Add these to the Vercel project (Production, Preview, and Development):

- `VITE_SUPABASE_URL=https://qxqihwbwbakseslwexkr.supabase.co`
- `VITE_SUPABASE_ANON_KEY=<Supabase publishable key>`

Use the publishable key from Supabase → Project Settings → API Keys. Never put a `service_role` or secret key in frontend environment variables.

## Create the first Owner

1. Open Supabase → Authentication → Users.
2. Create the Owner's user with the intended email and a strong password.
3. Open SQL Editor and run the query below, replacing the email with the exact Owner email:

```sql
update public.profiles
set role = 'owner',
    display_name = 'Owner'
where id = (
  select id
  from auth.users
  where lower(email) = lower('owner@example.com')
);
```

4. Confirm one profile was updated. Sign in to the app with that email and password.

New users created through Supabase Auth automatically receive the `barista` role. Never allow users to select their own role in the login screen.

## Create Barista accounts

For now, create Barista users in Supabase → Authentication → Users. Their profile is automatically created with the `barista` role. Do not promote them to Owner unless intentionally granting full access.

## Current implementation

- Supabase email/password sign-in and persistent sessions.
- Role is loaded from `public.profiles`; it is not selected by the user.
- POS reads active products from the database.
- Checkout writes transaction headers and line items.
- Owner-only product management, dashboard, and report views.
- Barista sees the cashier and transaction history only.

Account creation from inside the Owner dashboard, stock decrementing, printable receipt layout, and expanded date-range reports remain follow-up work.
