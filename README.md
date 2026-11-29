# NIRAJ DIGITAL SEVA

"Digital Services at Your Fingertips" · "सभी डिजिटल सेवाएँ अब घर बैठे"

Online service portal: Next.js (App Router), TypeScript, Tailwind CSS, Supabase, Lucide icons, PWA.

## 0. Read this first: what has and has not been tested

| Tested | How |
|---|---|
| Database rules, prices, payments, refunds, coupons, retention | Real PostgreSQL 16 with a small local imitation of Supabase login and storage |
| Customer and admin screens | Real screen code in a Chromium browser, with stand-ins for Next.js and Supabase |
| Payment, webhook, notification and cleanup server code | Real route code against the same database; Razorpay, WhatsApp and email were faked |

**Not tested yet:** installing the packages, `npm run build`, a real Supabase project, real file upload limits, real Razorpay,
WhatsApp and email, the install-app button on a real phone, and hosting. The build computer had no access to download packages.
Treat the first build and the checklist in section 9 as required steps. **Do not take real customer documents until they pass.**

## 1. What you need

- A computer with **Node.js 22 or newer** (https://nodejs.org)
- A free **Supabase** account (https://supabase.com)
- An email sending service for sign-up emails (see 3.4)
- Optional: Razorpay, WhatsApp Business Cloud API

## 2. Install and preview

Unzip the project, open a terminal inside the `niraj-digital-seva` folder, then:

```bash
npm install
npm test            # quick checks, should show: pass 7, fail 0
npm run build       # must finish without errors
npm run dev         # open http://localhost:3000
```

If `npm install` or `npm run build` shows an error, copy the complete message and send it to your developer or to Claude.
After the first successful install, keep the new file `package-lock.json`. It fixes the exact package versions.

Without Supabase keys the site runs in **preview mode**: services are listed, but there are no prices, logins or orders.

## 3. Set up Supabase

### 3.1 Create the database
Create a project (choose a region in India if offered). Open **SQL Editor** and run these files **one at a time, in this order**,
each once: copy the whole file, paste, press Run.

1. `supabase/migrations/0001_init.sql`
2. `supabase/migrations/0002_storage.sql`
3. `supabase/migrations/0003_operations.sql`
4. `supabase/migrations/0004_growth.sql`
5. `supabase/migrations/0005_audit_privacy.sql`
6. `supabase/seed.sql` (6 categories and 40 services; safe to run again)

**Never run anything from `supabase/tests/` on Supabase.** Those files are only for testing on a local computer.

### 3.2 Add your keys
```bash
cp .env.example .env.local          # Windows: copy .env.example .env.local
```
Open `.env.local` and fill in, from Supabase **Project Settings → API Keys** (and the project URL):

| Name | Value | Secret? |
|---|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Project URL | No |
| `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | Publishable key | No |
| `SUPABASE_SECRET_KEY` | Secret key | **Yes. Never share it.** |
| `NEXT_PUBLIC_SITE_URL` | `http://localhost:3000`, later your real address | No |
| `CRON_SECRET` | Random text, 16 characters or more | **Yes** |

Stop the website (Ctrl+C) and run `npm run dev` again after any change.

### 3.3 Login addresses
In **Authentication → URL Configuration**, set **Site URL** to your website address. Add these **Redirect URLs**
(for localhost now, and your real address later): `/login` and `/reset-password`, for example `http://localhost:3000/login`.
Keep **Confirm email** switched on.

### 3.4 Sign-up emails (required before real customers)
Supabase's built-in email sends **only to members of your own Supabase team** and allows very few messages per hour.
Customers would not receive their confirmation email. Add your own email service under **Authentication → SMTP settings**.
Guide: https://supabase.com/docs/guides/auth/auth-smtp

For your first test, register with the same email address as your Supabase account.

## 4. Make yourself the admin

1. On your website, open **Register** and create your account. Confirm the email.
2. In Supabase **SQL Editor**, run this with your email:

```sql
update public.profiles set role = 'admin'
where id = (select id from auth.users where email = 'YOUR-EMAIL@example.com');
```

3. Open `http://localhost:3000/admin`. Use a long password that you use nowhere else.

Add staff later from **Admin → Staff**. Staff can handle orders and support but cannot see revenue or change prices or settings.

## 5. Daily use (no programming needed)

| I want to | Go to |
|---|---|
| Set a price | **Services & Prices**: fill *Our charge* and *Govt fee* (0 if none), press **Save price** |
| Stop or restart a service | **Services & Prices** → Disable / Enable |
| Add a service, change its name, documents, questions or urgent charge | **Services & Prices** → **+ Add new service** or **Edit all** |
| Add or hide a category | **Categories** |
| Change name, logo, phone, address, UPI ID, QR, hours, social links | **Settings** |
| Handle an order | **Orders** → open it: view documents, change status, message the customer, add private notes, upload the finished file |
| Confirm a UPI payment | See below |
| Refund | Open the order → **Start a refund**. Send the money yourself, then enter the refund reference |
| Offer a discount or reward a referrer | **Coupons & Referrals** |
| See daily, weekly, monthly figures | **Reports** (can download for Excel) |
| Reply to customers | **Support** |
| See who changed what | **Activity Log** |

**No service can be ordered until you set both fees.** No prices are built into the code. Check every government fee on the
official portal, and check each service's required documents: the starter lists are suggestions, not official lists.

### Confirming a UPI payment
1. Open your **bank statement or bank app**. Do not rely on a screenshot, an SMS forwarded by the customer, or the UTR the customer typed.
2. Find the money. Check the amount and the 12-digit UTR.
3. Open the order, enter the UTR and amount, and verify. A wrong amount or a reused UTR is refused.

Before going live, scan your own QR, check the payee name, and pay ₹1 from another phone to test it.

## 6. Optional services

Leave a section empty to keep that feature off.

### 6.1 Razorpay
1. Start in **Test Mode**. Put `RAZORPAY_KEY_ID` and `RAZORPAY_KEY_SECRET` in your settings.
2. Razorpay → **Webhooks**: URL `https://YOUR-SITE/api/payments/razorpay/webhook`, event **payment.captured**.
   Choose a secret and put the same text in `RAZORPAY_WEBHOOK_SECRET`. The webhook needs a public (hosted) address.
3. Turn on **automatic payment capture** in Razorpay. Otherwise payments may never reach "captured".
4. Set `NEXT_PUBLIC_RAZORPAY_ENABLED=true` and rebuild.
5. Test a success, a failure and a repeated click before using live keys.

An order becomes paid only through the signed webhook or your own bank check. If money arrives with a wrong amount, twice,
or for a closed order, it is recorded as a payment alert on the admin **Payments** page for you to check.
Razorpay refunds are sent from the Razorpay dashboard; the website only records them.

### 6.2 Email order updates
Create a https://resend.com account, verify your domain, then fill `RESEND_API_KEY`, `EMAIL_FROM` and `ADMIN_EMAIL`
(you receive an email for each new order). This is separate from the sign-up email in 3.4.

### 6.3 WhatsApp
The "chat on WhatsApp" buttons need only your number in **Settings**.

Automatic messages need Meta's WhatsApp Business Cloud API. Create these templates and wait for approval.
Customer templates need **English (`en`) and Hindi (`hi`)** versions with three variables:
{{1}} name, {{2}} Order ID, {{3}} service.

`nds_new_order`, `nds_payment_confirmed`, `nds_document_required`, `nds_processing`, `nds_completed`, `nds_rejected`

Example for `nds_new_order`: "Hello {{1}}, we received order {{2}} for {{3}}."

For your own alert, create `nds_admin_new_order` in `en`, with the same three variables. Then fill `WHATSAPP_TOKEN`
(use a permanent token), `WHATSAPP_PHONE_NUMBER_ID` and, if you do not use admin email, `ADMIN_WHATSAPP`.
Only customers who tick the WhatsApp box receive messages. Meta may charge for them.
The sending code uses Graph API version `v23.0` (in `src/lib/notify.ts`). Check that Meta still supports it when you set this up.

## 7. Put it online

The project is prepared for Vercel; any host that runs Next.js also works.

1. Upload the project to a **private** GitHub repository. Never upload `.env.local`.
2. Import it into your host and add every value from `.env.local` to the host's environment settings.
3. Set `NEXT_PUBLIC_SITE_URL` to your real `https://` address and update section 3.3.
4. Deploy, then complete section 9.

**Plan terms:** check that your hosting plan allows business use. As far as I know, Vercel's free Hobby plan is for
non-commercial use only; confirm this in Vercel's current terms. Also review Supabase's current free-plan limits on
inactivity and backups. For a real business, plan for paid hosting.

**Daily jobs:** `vercel.json` schedules two jobs: deleting expired documents, and retrying failed messages. Vercel sends
`CRON_SECRET` automatically. On another host, schedule a daily request to each address with the header
`Authorization: Bearer YOUR_CRON_SECRET`:

- `/api/cron/retention` (handles up to 100 files per run; run it more often if you get many orders)
- `/api/cron/notifications`

Check once a week that these jobs succeed in your host's logs. If they stop, old documents are not deleted.

## 8. Security and legal

Built in: row level security, private document storage, short-lived document links, file type checks, 5 MB and 20-files-per-order
limits, server-side payment checks, activity log, and forms that refuse questions asking for OTPs, passwords or PINs.

Limits on request rates cover **new orders (5 per hour) and support tickets (5 per day)**. Login limits come from Supabase.
There is no general rate limit on other requests, including coupon checks. Before wide launch, add your host's firewall
rate limits and enable CAPTCHA in Supabase Authentication (CAPTCHA also needs a code change on the login and register forms).

Files are **not virus scanned**. Open customer files on an up-to-date computer.

Your duties:
- Have a qualified person review the Privacy Policy and Terms, and add your real refund and complaint details.
- Review your duties under India's Digital Personal Data Protection Act 2023 and Rules 2025. The rules take effect in phases;
  the main business duties are reported to apply from **13 May 2027**. Confirm the dates in the official Gazette.
- Offer only services you are authorised to provide. Follow CSC, UIDAI, passport and RTPS rules. Do not suggest that
  this is a government website.
- Use two-step login on Supabase, hosting, email, bank and Razorpay accounts.
- Plan backups. Database backups do not necessarily include uploaded files.

## 9. Launch checklist (use test data and Razorpay Test Mode)

- [ ] `npm run build` finishes without errors
- [ ] Register, confirm email, log in, log out, reset password
- [ ] A second, normal account **cannot** open `/admin/settings` or another customer's order address
- [ ] Set a price; place an order with PDF and photo uploads from an Android phone
- [ ] In Supabase Storage, `order-documents` and `deliverables` are **Private** (only `branding` is public)
- [ ] As admin, open a document, ask for another one, upload a finished file; the customer can download it
- [ ] UPI QR shows the correct name and amount; verify a ₹1 real payment, then handle its refund
- [ ] Razorpay test payment turns the order to paid (if used)
- [ ] Email and WhatsApp messages arrive (if used)
- [ ] Invoice → **Print / Save as PDF** looks right, including Hindi text
- [ ] Both daily jobs run successfully when triggered from your host
- [ ] Switch Hindi/English; install the app on a phone

## 10. How some features work (differences you might not expect)

- **Tracking:** the customer must be logged in, and the Order ID and mobile number must match their own order.
  The mobile number is **not verified by SMS OTP**. Login verification is by email.
- **Invoice:** made in the browser; "Print / Save as PDF" creates the PDF. It is not a GST tax invoice.
- **Referrals:** the site counts them; you give the reward by creating a personal coupon.
- **Admin screens** are in English. Customer pages offer Hindi and English; your own service names and messages
  appear as you type them.
- **Offline:** the installed app shows an offline notice only. Orders and documents are never saved on the device for offline use.

## 11. Project structure

```
src/app/            pages (customer and /admin) and server routes (/api)
src/components/     screens and shared parts (admin/ holds the dashboard)
src/lib/            database access, checks, payments, notifications, translations
src/data/           starter catalog used in preview mode
supabase/migrations database setup, run in number order
supabase/seed.sql   starter categories and services
supabase/tests/     local database tests only
tests/              logic tests
public/             app icons, offline page, service worker
scripts/            helper scripts
```

For developers: `npm run typecheck` (after install), `npm test`, `npm run test:db` (needs local PostgreSQL 15+ on Linux or macOS;
it creates and removes a temporary database).

## 12. Common problems

| Problem | Likely fix |
|---|---|
| Yellow "preview" bar stays | Check the two `NEXT_PUBLIC_SUPABASE_...` values, then restart or redeploy |
| No confirmation email | See 3.4; check spam and Supabase Authentication logs |
| Service cannot be ordered | Set both fees; check the service and category are enabled |
| "Permission" message on `/admin` | Run the command in section 4, then log out and in |
| No UPI QR | Add your UPI ID or QR image in **Settings** |
| Paid on Razorpay but still pending | Check webhook delivery, secret, auto-capture and `SUPABASE_SECRET_KEY` |
| No messages | Check keys, template approval and host logs. Automatic retries stop after 5 tries or 3 days |
