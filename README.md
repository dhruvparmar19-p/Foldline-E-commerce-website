# FOLDLINE — Clothing Store (Supabase edition, with Admin Dashboard)

A fully serverless clothing storefront: React (Vite) frontend, Postgres +
Row Level Security for data, Supabase Edge Functions for anything that
needs a secret (payments, email, admin actions), and real Razorpay
payment processing.

```
foldline-supabase/
├── supabase/
│   ├── migrations/
│   │   ├── 0001_init.sql                 products/orders schema, RLS, seed data
│   │   ├── 0002_create_order_function.sql atomic order-creation RPC
│   │   └── 0003_admin_and_fulfillment.sql admin_users, is_admin(), fulfillment_status, admin RLS
│   └── functions/
│       ├── razorpay-create-order/   opens a Razorpay order
│       ├── razorpay-verify-payment/ verifies Razorpay's checkout signature
│       ├── razorpay-webhook/        server-to-server payment confirmation
│       ├── create-order/            atomic order insert + confirmation email
│       ├── get-order/               order lookup (confirmation page)
│       ├── get-shipping/            shipping status timeline (tracking page)
│       ├── admin-update-order-status/  admin-only: mark shipped/delivered/etc + email
│       ├── admin-refund-order/         admin-only: real Razorpay refund + email
│       └── _shared/                 cors.ts, email.ts (Resend), adminAuth.ts
└── frontend/                        React storefront + admin dashboard
```

## 1. Create a Supabase project & install the CLI

If you haven't already:

1. https://supabase.com → New project. Note the **Project URL**, **anon
   public key** (Settings → API), and **Project Reference ID**.
2. Install the CLI: `brew install supabase/tap/supabase` (macOS), or see
   https://supabase.com/docs/guides/cli/getting-started for other OSes.
3. `supabase login`, then from the `supabase/` folder:
   ```bash
   cd supabase
   supabase link --project-ref your-project-ref
   ```

## 2. Push the database schema

```bash
supabase db push
```

This runs all three migrations: products/orders tables + RLS, the atomic
order-creation function, and the new admin/fulfillment-status additions.

## 3. Get Razorpay API keys

1. https://dashboard.razorpay.com/signup — you land in **Test Mode** by
   default; build against this first, no real money involved.
2. **Settings → API Keys → Generate Test Key** → copy the Key Id and Key Secret.
3. Store them as Supabase secrets:
   ```bash
   supabase secrets set RAZORPAY_KEY_ID=rzp_test_xxxxxxxxxxxx
   supabase secrets set RAZORPAY_KEY_SECRET=your_test_key_secret
   ```

### (Optional) webhook, for extra reliability

Dashboard → **Settings → Webhooks** → URL
`https://<project-ref>.supabase.co/functions/v1/razorpay-webhook`,
events `payment.captured` + `payment.failed`, set a Webhook Secret, then:

```bash
supabase secrets set RAZORPAY_WEBHOOK_SECRET=your_webhook_secret
```

## 4. Get a Resend API key (for emails)

1. https://resend.com/signup — free tier is generous.
2. Dashboard → **API Keys → Create API Key**.
3. Store it:
   ```bash
   supabase secrets set RESEND_API_KEY=re_xxxxxxxxxx
   ```
4. For real testing, you can send from `onboarding@resend.dev` with no
   further setup — emails will actually arrive. Before going live, verify
   your own domain in Resend (Domains → Add Domain) and then:
   ```bash
   supabase secrets set EMAIL_FROM="FOLDLINE <orders@yourdomain.com>"
   ```

## 5. Deploy all Edge Functions

```bash
supabase functions deploy razorpay-create-order
supabase functions deploy razorpay-verify-payment
supabase functions deploy razorpay-webhook --no-verify-jwt
supabase functions deploy create-order
supabase functions deploy get-order
supabase functions deploy get-shipping
supabase functions deploy admin-update-order-status
supabase functions deploy admin-refund-order
```

## 6. Create your admin account

There's no signup form for admins on purpose — you grant access
deliberately, once, per person.

1. In the Supabase Dashboard → **Authentication → Users → Add user** →
   create yourself an account with an email + password (or have that
   person sign up however you prefer — this project doesn't ship a
   public signup form).
2. Copy that user's **UID** from the Users table.
3. Dashboard → **SQL Editor**, run:
   ```sql
   insert into admin_users (user_id) values ('paste-the-uid-here');
   ```
4. That's it — this account can now sign in at `/admin/login`.

To add more admins later, repeat steps 1–3 for each person. To revoke
access: `delete from admin_users where user_id = '...';`

## 7. Run the frontend

```bash
cd frontend
npm install
cp .env.example .env
# edit .env with your Project URL + anon key
npm run dev
```

Open `http://localhost:5173` for the storefront, `http://localhost:5173/admin/login` for the dashboard.

---

## What each new feature actually does

### Admin dashboard (`/admin`)

- **Orders** (`/admin/orders`) — every order, with payment status, fulfillment
  status, and a dropdown to move it through `processing → shipped →
delivered` (or `cancelled`), plus a **Refund** button for paid orders.
  Reading the list happens as a direct, RLS-permitted Supabase query
  (fast, no extra function call); changing status or refunding goes
  through an Edge Function, because those need to also send an email
  and, for refunds, call Razorpay with a secret key.
- **Stock** (`/admin/products`) — edit any product's stock number directly.
  This is a plain authenticated table update — RLS's `"Admins can update
products"` policy is what makes this safe to do straight from the
  frontend, no Edge Function required.
- **Analytics** (`/admin/analytics`) — total revenue, order count, average
  order value, and top products by units sold, computed client-side from
  your orders. This is intentionally simple ("basic" analytics as
  requested) — for real historical reporting at scale, move this logic
  into a Postgres view or scheduled aggregation instead of recomputing
  from every order on each page load.

### Who can access it

Access is controlled by Row Level Security, not by hiding the URL — even
if someone finds `/admin`, they can't read or change anything without
being in the `admin_users` table. The `is_admin()` Postgres function
(migration 0003) is the single source of truth every policy and every
admin Edge Function checks against.

### Email notifications

Three emails, all sent via Resend from inside Edge Functions (never from
the browser, since that's where the API key lives):

- **Order confirmation** — sent from `create-order`, right after a
  successful atomic order insert. It's wrapped in try/catch — a failed
  email never fails the order itself, since payment has already gone
  through by that point.
- **Shipping update** — sent from `admin-update-order-status` when an
  admin marks an order `shipped` or `delivered`.
- **Refund confirmation** — sent from `admin-refund-order` after a
  successful Razorpay refund.

If `RESEND_API_KEY` isn't set, emails are silently skipped (logged, not
thrown) so the rest of the app keeps working during development.

### Fulfillment status vs. payment status

These are deliberately separate columns. `payment_status` (`pending` /
`paid` / `failed` / `refunded`) tracks the money. `fulfillment_status`
(`processing` / `shipped` / `delivered` / `cancelled` / `refunded`)
tracks the physical order. An order can be `paid` + `processing` at the
same time — that's normal, not a bug.

---

## Test payments (Razorpay Test Mode)

| Method     | Test value                                                |
| ---------- | --------------------------------------------------------- |
| Card       | `4111 1111 1111 1111`, any future expiry, any CVV         |
| UPI        | success: `success@razorpay` · failure: `failure@razorpay` |
| Netbanking | pick any bank, Razorpay's test flow auto-succeeds         |

Full list: https://razorpay.com/docs/payments/payments/test-card-details/

## Going live

1. Razorpay: complete business KYC (Dashboard → Activate Account),
   generate **Live Mode** keys, swap the two Razorpay secrets — no code
   changes needed.
2. Resend: verify your own sending domain, set `EMAIL_FROM` to an
   address on it.
3. Everything else (schema, RLS, admin dashboard, order logic) is
   already production-shaped — it doesn't distinguish test vs. live mode
   itself, it just does whatever the configured keys tell it to.

## Notes

- Prices are in INR. Adjust `frontend/src/constants.js` for your market.
- Product photography was intentionally replaced with original line-art
  illustrations (`GarmentArt.jsx`) so the catalog doesn't depend on
  licensed images.
- Running locally instead of against your hosted project: `supabase
start` + `supabase db reset` + `supabase functions serve`, then point
  `frontend/.env` at the local URL/key `supabase status` prints. Local
  webhook testing needs a tunnel (e.g. `ngrok http 54321`), since
  Razorpay's servers can't reach `localhost` directly.

<!-- FL-22903A71 -->
