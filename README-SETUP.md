# Ini's Collections — complete commerce starter

Includes the luxury storefront, customer sign-in/sign-up, account page, admin dashboard, product CRUD, stock fields, image upload, order/customer management, Supabase schema/RLS/storage and Paystack Edge Function starter.

## Install
Copy `src`, `public`, `supabase`, `package.json`, `vite.config.js`, `index.html` and `.env.example` into your existing project. Do not copy `node_modules`.
In PowerShell from the project folder:
```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
npm install
Copy-Item .env.example .env.local
npm run dev
```

## Supabase
1. Create a Supabase project.
2. Put the project URL and publishable/anon key in `.env.local` as `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`.
3. Run `supabase/schema.sql` in Supabase SQL Editor.
4. Create the owner's account through the storefront. Confirm email if enabled.
5. In SQL Editor promote only the owner's account:
```sql
update public.profiles set role='admin'
where id=(select id from auth.users where email='OWNER_EMAIL');
```
6. Open `/admin` and sign in.

## Paystack
Install Supabase CLI, login, and link your project. Never place the Paystack secret in Vite/browser code.
```powershell
supabase secrets set PAYSTACK_SECRET_KEY=sk_test_REPLACE_ME SITE_URL=http://localhost:5173
supabase functions deploy paystack-initialize
supabase functions deploy paystack-verify
```
Test using Paystack test keys first. Set SITE_URL to the final HTTPS domain before launch.

## Important before taking real orders
- The six products are demo samples; replace them in Admin → Products with real items, photos, prices and stock.
- The starter checkout uses the signed-in email and does not yet collect delivery address, delivery charge or delivery instructions.
- Add Paystack webhook handling and transactional/locked stock decrement before production to prevent simultaneous checkouts overselling stock.
- Email receipts, carrier tracking, shipping integrations, privacy policy, terms, refunds and production deployment are not included.
- Customer order history UI is a starter placeholder; admin can view orders and update fulfilment status.
- Webmail is separate from website hosting; configure domain mailboxes after acquiring the domain.
