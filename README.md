<div align="center">

# Brightloop

### Subscription billing that runs itself

Plans, quotations, recurring invoices, taxes, discounts, payments, a self-service customer portal and revenue reports — in one app.

Built for the **Odoo Hackathon**.

![React](https://img.shields.io/badge/React_18-20232A?logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0F172A?logo=tailwindcss&logoColor=38BDF8)
![Node.js](https://img.shields.io/badge/Node.js_20+-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)

<img src="docs/screenshots/dashboard.png" alt="Brightloop staff dashboard" width="900">

</div>

---

## Contents

- [What is Brightloop?](#what-is-brightloop)
- [Try it in 2 minutes](#try-it-in-2-minutes)
- [Who uses it](#who-uses-it)
- [How it works — the big picture](#how-it-works--the-big-picture)
- [Step-by-step guide](#step-by-step-guide)
  - [1. Set up what you sell](#1-set-up-what-you-sell-admin)
  - [2. Create a subscription and send a quotation](#2-create-a-subscription-and-send-a-quotation-staff)
  - [3. The customer approves the offer](#3-the-customer-approves-the-offer-customer)
  - [4. Activate and bill automatically](#4-activate-and-bill-automatically)
  - [5. Get paid](#5-get-paid)
  - [6. Track the business](#6-track-the-business)
  - [7. The customer portal](#7-the-customer-portal)
- [Features in detail](#features-in-detail)
- [How the money is calculated](#how-the-money-is-calculated)
- [Security](#security)
- [Architecture](#architecture)
- [Project structure](#project-structure)
- [Configuration](#configuration)
- [Tests and performance](#tests-and-performance)
- [Troubleshooting](#troubleshooting)
- [More documentation](#more-documentation)

---

## What is Brightloop?

Companies that sell software seats, support contracts or any service billed every month or year spend a lot of time on the same routine: preparing offers, raising invoices on the right date, applying the right tax and discount, chasing unpaid bills and answering "what do I owe?" emails.

Brightloop does that routine for them:

- **Staff** build an offer from a template in seconds and send it as a quotation.
- **Customers** approve it from their own portal.
- **Invoices** are created automatically on every billing date, with tax and discounts already applied.
- **Payments** are recorded (or paid online by the customer), and overdue bills are flagged on their own.
- **Managers** see recurring revenue, collections and who to chase on one dashboard.

---

## Try it in 2 minutes

### Windows — one click

1. Install [Node.js LTS](https://nodejs.org) (version 20 or newer). Nothing else is needed.
2. Download or clone this repository.
3. Double-click **`run.bat`**.

The first run installs everything, creates the database, loads demo data and opens **http://localhost:5173** in your browser.

| Command | What it does |
|---|---|
| `run.bat` | Starts the app and keeps your data (applies any updates) |
| `run.bat reset` | Wipes everything and loads fresh demo data |

> **No PostgreSQL? No problem.** If PostgreSQL is already running on port 5432 (user `postgres`, password `1234`), Brightloop uses it. Otherwise it starts its own built-in PostgreSQL on port 5433 — no install, no password to set.

### Demo accounts

Every demo account uses the password **`Admin@1234`**.

| Email | Role | Lands on |
|---|---|---|
| `admin@brightloop.dev` | Admin | Staff dashboard, with full setup access |
| `staff@brightloop.dev` | Billing staff | Staff dashboard |
| `customer@brightloop.dev` | Customer (Meera Designs) | Customer portal |

The demo data includes 15 customers, 41 subscriptions in every status, about 60 invoices (paid, part-paid, overdue and draft), 10 catalog services, 3 plans, 3 discounts and 3 quotation templates.

<details>
<summary><b>macOS / Linux / manual setup</b></summary>

You need Node.js 20+ and a PostgreSQL database.

```bash
git clone https://github.com/kailas00/brightloop-subscription-management.git
cd brightloop-subscription-management

# Terminal 1 — API on http://localhost:4000
cd server
cp .env.example .env        # then set DATABASE_URL to your PostgreSQL
npm install
npm run db:setup            # create tables + load demo data
npm run dev

# Terminal 2 — web app on http://localhost:5173
cd client
cp .env.example .env
npm install
npm run dev
```

`npm run db:update` updates the tables and keeps your data.
</details>

---

## Who uses it

Brightloop has one sign-in page. After signing in, each person is taken to the screens that fit their role.

| Role | What they do | Where they work |
|---|---|---|
| **Admin** | Sets up products, plans, taxes, discounts and staff accounts. Can run billing manually. | Staff app (all pages) |
| **Billing staff** | Turns customer requests and templates into subscriptions, sends quotations, confirms invoices, records payments. | Staff app (setup pages are read-only) |
| **Customer** | Approves offers, requests new services, pays bills, pauses or ends plans where the plan allows it. | Customer portal |

<details>
<summary><b>Full permission table</b></summary>

| Capability | Admin | Billing staff | Customer |
|---|:-:|:-:|:-:|
| Create staff accounts | ✔ | | |
| Edit products, plans, taxes | ✔ | view only | |
| Edit discounts | ✔ | view only | |
| Templates, customers, subscriptions, invoices, payments | ✔ | ✔ | |
| Dashboard and reports | ✔ | ✔ | |
| Run billing manually | ✔ | | |
| See own plans and bills, approve offers, pay | | | ✔ |
| Request a new service from the catalog | | | ✔ |
</details>

---

## How it works — the big picture

```mermaid
flowchart LR
    subgraph Setup["① Setup (Admin)"]
        P[Products & variants] --> PL[Plans]
        T[Taxes] --> P
        D[Discounts]
        QT[Quotation templates]
    end

    subgraph Sell["② Sell (Staff)"]
        R[Customer request<br/>from portal] --> S
        QT --> S[Draft subscription]
        S -->|send| Q[Quotation]
    end

    subgraph Approve["③ Approve (Customer)"]
        Q -->|approve in portal| C[Confirmed]
    end

    subgraph Bill["④ Bill (Automatic)"]
        C -->|activate| A[Active]
        A -->|every billing date| I[Invoice<br/>tax + discounts applied]
    end

    subgraph Pay["⑤ Get paid"]
        I --> PY[Payment<br/>staff records or<br/>customer pays online]
        PY --> PD[Paid]
        I -.->|past due date| OD[Overdue → Who to chase]
    end

    PD --> RP[⑥ Dashboard & reports]
    OD --> RP
```

### The subscription lifecycle

Every subscription moves through clear stages. Buttons on the page only show the moves that are allowed right now, and every move is saved in a timeline.

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Quotation: send
    Quotation --> Confirmed: customer or staff confirms
    Confirmed --> Active: activate (first invoice is created)
    Active --> Paused: pause (if plan allows)
    Paused --> Active: resume
    Active --> Closed: close (if plan allows)<br/>or automatically at expiry
    Paused --> Closed: close
    Draft --> Cancelled: cancel
    Quotation --> Cancelled: cancel
    Confirmed --> Cancelled: cancel
    Active --> Active: renew (extends expiry)
    Closed --> [*]
    Cancelled --> [*]
```

Guard rails built into the lifecycle:

- A quotation **can't be confirmed after its "valid until" date**, so old prices are never accepted by mistake.
- An empty quotation (no product lines) can't be sent or confirmed.
- Pause, close and renew only appear if the **plan** allows them.

---

## Step-by-step guide

This guide follows one sale from start to finish. Sign in as `admin@brightloop.dev` to follow along.

### 1. Set up what you sell *(Admin)*

**Products** are the services you sell. Each product has a sales price, a cost price (so you can see the margin), a default tax and optional **variants** — for example *ERP Connector → Brand: Odoo (+₹560)* or *SAP (+₹900)*. Products marked *In customer catalog* appear in the customer portal with a picture and feature list.

<img src="docs/screenshots/products.png" alt="Products page" width="850">

**Plans** decide *how often* a customer is billed (daily, weekly, monthly or yearly) and the rules for the contract:

| Plan rule | Meaning |
|---|---|
| Minimum quantity | e.g. the Annual Enterprise plan needs at least 5 seats |
| Plan fee | An optional fixed fee billed every period (e.g. ₹5,000 per year) |
| Can be paused | Customer or staff can pause billing |
| Can be closed early | The contract can be ended before expiry |
| Can be renewed | Expiry can be extended |
| Closes automatically | The subscription closes itself on its expiry date |
| Available from / until | Only offer the plan between these dates |

<img src="docs/screenshots/plans.png" alt="Plans page" width="850">

**Taxes** can be a percentage (GST 18%) or a fixed amount per unit. **Discounts** can be a percentage or a fixed amount, applied to *specific products* (automatic) or to a *whole subscription* (attached by staff). Each one can have a minimum quantity or purchase, start and end dates, and a usage limit. The status updates itself: *Active*, *Scheduled*, *Expired*, *Used up*.

<img src="docs/screenshots/discounts.png" alt="Discounts page" width="850">

**Quotation templates** are ready-made offers — a plan plus product lines and how long the offer stays valid — so staff don't build common bundles from scratch.

<img src="docs/screenshots/templates.png" alt="Quotation templates" width="850">

### 2. Create a subscription and send a quotation *(Staff)*

Go to **Subscriptions → New subscription**. Pick a template (it fills in the plan, product lines and validity), choose the customer and adjust quantities. The **Estimated per period** box updates as you type.

<img src="docs/screenshots/subscription-new.png" alt="New subscription form filled from a template" width="850">

Saving creates a **Draft**. Click **Send** to turn it into a **Quotation**. The progress bar at the top shows where it is, the side panel shows the plan rules, and the timeline records who did what.

<img src="docs/screenshots/subscription-quotation.png" alt="A subscription in Quotation stage" width="850">

> **Customer requests.** Customers can also ask for a service from the portal. Their request arrives as a Draft marked *Customer request* (it shows on the dashboard under *Waiting for you today*), and the account manager is emailed. Staff price it and send it back as a quotation.

### 3. The customer approves the offer *(Customer)*

Sign in as `customer@brightloop.dev`. The offer appears on the portal home under **Waiting for you**. The customer sees exactly what they get, the price per period with tax, the start date and how long the offer is valid, and clicks **Approve offer**.

<img src="docs/screenshots/portal-offer.png" alt="Customer reviewing an offer in the portal" width="850">

### 4. Activate and bill automatically

Once confirmed, staff click **Activate**. From then on Brightloop bills on its own:

- **The first invoice is created on activation.**
- **A daily job (02:00)** creates the invoice for every subscription whose billing date has come. If the server was off for a few days, the next run catches up on every missed period.
- **An invoice is never created twice** for the same period — even if two people click *Generate* at once or the scheduled run overlaps a manual one. This is enforced by the database itself.
- Admins can also click **Run billing now** on the dashboard.

The subscription page shows every product line with discounts and tax, the total per period, the next billing date and all invoices raised so far.

<img src="docs/screenshots/subscription-active.png" alt="An active subscription with invoice history and timeline" width="850">

New invoices start as **Draft** so staff can check them, then **Confirm** (one at a time or in bulk from the Invoices list). Confirming makes them visible to the customer; **Send** emails them.

<img src="docs/screenshots/invoices.png" alt="Invoices list" width="850">

### 5. Get paid

Each invoice is a printable document with the service period, due date, tax per line, payments received and the balance due.

<img src="docs/screenshots/invoice-detail.png" alt="Invoice with a partial payment and balance due" width="850">

**Staff record payments** by cash, bank transfer, card, UPI or cheque. Part payments are allowed — the invoice stays open with the remaining balance until it is fully paid.

<img src="docs/screenshots/record-payment.png" alt="Record payment dialog" width="850">

**Customers can pay online** from the portal by card, UPI or bank transfer *(demo checkout — no real money moves)*.

<img src="docs/screenshots/portal-pay.png" alt="Customer paying a bill online" width="850">

An invoice past its due date that isn't fully paid is marked **Overdue** automatically, and shows up in *Who to chase* on the dashboard.

### 6. Track the business

The **dashboard** opens with what needs attention today: customer requests to price, draft invoices to confirm, overdue bills and offers about to expire. Below that are monthly recurring revenue (MRR), money collected this month, outstanding and overdue totals, a 12-month *invoiced vs collected* chart, subscriptions by status, who to chase, and who is billed next.

**Reports** lets you pick a date range (this month, last month, quarter, year or custom) and shows collections, invoicing, new and closed subscriptions, recurring revenue per plan, and the full overdue list, which you can export to CSV.

<img src="docs/screenshots/reports.png" alt="Reports page" width="850">

> **Tip:** press <kbd>Ctrl</kbd> + <kbd>K</kbd> (or <kbd>⌘</kbd> + <kbd>K</kbd>) anywhere in the staff app to jump to any page.

### 7. The customer portal

Customers get a simple, separate site. Its home page answers the question they care about first — *"what do I owe?"* — in one line, then lists offers waiting for approval, their services and suggestions from the catalog.

<img src="docs/screenshots/portal-home.png" alt="Customer portal home" width="850">

| Portal page | What the customer can do |
|---|---|
| **Home** | See the amount to pay and when, approve offers, view services, contact their account manager |
| **My plans** | See every plan with its next bill; pause, resume or end it if the plan allows |
| **Add a service** | Browse the catalog with pictures and features and request a service (nothing is charged until they approve an offer) |
| **Bills & payments** | View every bill, print or save it as PDF, and pay online |
| **Account & help** | Update their name and change their password |

<img src="docs/screenshots/portal-catalog.png" alt="Customer service catalog" width="850">

<details>
<summary><b>More screenshots</b></summary>

| | |
|:-:|:-:|
| **Landing page with sign-in**<br><img src="docs/screenshots/landing.png" width="420"> | **Customer sign-up**<br><img src="docs/screenshots/signup.png" width="420"> |
| **Subscriptions list with status tabs**<br><img src="docs/screenshots/subscriptions.png" width="420"> | **Customers**<br><img src="docs/screenshots/customers.png" width="420"> |
| **Payments**<br><img src="docs/screenshots/payments.png" width="420"> | **Taxes**<br><img src="docs/screenshots/taxes.png" width="420"> |
| **Staff & access (admin only)**<br><img src="docs/screenshots/users.png" width="420"> | **Ctrl + K command menu**<br><img src="docs/screenshots/command-menu.png" width="420"> |
| **Portal — My plans**<br><img src="docs/screenshots/portal-plans.png" width="420"> | **Portal — Plan detail**<br><img src="docs/screenshots/portal-plan-detail.png" width="420"> |
| **Portal — Bills & payments**<br><img src="docs/screenshots/portal-bills.png" width="420"> | |

</details>

---

## Features in detail

**Accounts and sign-in**
- One sign-in page for everyone; each role lands on its own home.
- Customer self sign-up with a strong password rule (more than 8 characters, upper case, lower case and a special character) and a unique email.
- Password reset by email with a single-use link that expires in 30 minutes.
- Admins create staff accounts and can disable them.

**Catalog**
- Products with types (software, add-on, service, physical), sales and cost price, variants with extra prices, default tax, picture, tagline and features.
- Plans billed daily, weekly, monthly or yearly — or every *N* periods — with the rules listed in the [guide](#1-set-up-what-you-sell-admin).
- Archiving instead of deleting, so old invoices always keep their products.

**Selling**
- Quotation templates for common bundles.
- Subscriptions with product lines, quantities, prices, taxes, payment terms, start and expiry dates, and an optional discount.
- Prices are **copied onto the subscription** when it is created, so changing a product's price later never changes an existing contract.
- Requests from the customer portal arrive as drafts for staff to price.

**Billing**
- Automatic invoices on every billing date, plus manual *Generate next invoice*.
- Daily scheduled run with catch-up for missed days.
- A database rule makes double billing impossible.
- Plan fees, product discounts, subscription discounts and per-line tax, all applied automatically.
- Sequential numbers: `SUB/2026/00001`, `INV/2026/00001`, `PAY/2026/00001`.
- Bulk confirm, send by email, cancel, and print or save as PDF.

**Payments**
- Full or part payments by cash, bank transfer, card, UPI, cheque or other.
- Overdue status worked out live from the due date, so it is never out of date.
- Online payment for customers in the portal (demo checkout).

**Reporting**
- Dashboard with a *today* to-do list, MRR, collected, outstanding, overdue, revenue trend, status breakdown, *who to chase* and *next to bill*.
- Reports by date range, MRR by plan and an overdue list with CSV export.

**Usability**
- <kbd>Ctrl</kbd> + <kbd>K</kbd> command menu, deep links to tabs, and a portal that works on phones.
- Pages that use charts load on demand, so the rest of the app stays fast.

---

## How the money is calculated

Here is one line from the demo invoice above (`INV/2026/00020`):

| Step | Rule | Example |
|---|---|---|
| Unit price | Product price + variant extra price, saved on the subscription | Loop CRM seat = ₹1,200.00 |
| Line amount | Unit price × quantity | 1 × ₹1,200.00 = ₹1,200.00 |
| Discount | Best matching product discount, plus any subscription discount spread across lines | none on this line |
| Tax | Product's tax on the **discounted** amount | 18% × ₹1,200.00 = ₹216.00 |
| Line total | Amount − discount + tax | **₹1,416.00** |

The rules in full:

1. **Plan fee** (if any) is billed as its own line every period.
2. **Product discounts** apply automatically when a line meets the minimum quantity or purchase. If several match, the best one wins.
3. **Subscription discounts** are spread across lines in proportion to their value, so tax is always charged on the discounted amount.
4. A discount **stops on its own** when it expires, is switched off, or reaches its usage limit (each invoice it lands on counts once).
5. **Tax** is either a percentage of the line or a fixed amount per unit. The computed tax is saved on the invoice line, so changing a tax rate never changes past invoices.
6. **Billing period** runs from the billing date to the day before the next one. Month-end dates are handled (31 Jan → 28 Feb).
7. **Due date** = invoice date + the subscription's payment terms (in days).
8. **Paid** when payments add up to the total. **Overdue** when confirmed, not fully paid and past the due date.
9. No invoice is created for periods starting on or after the expiry date. Plans set to close automatically close the subscription at expiry.

Money is stored as `DECIMAL(12,2)` and rounded in one place, so there are no floating-point errors.

---

## Security

| Risk | How Brightloop handles it |
|---|---|
| Session stolen by a malicious script | Login token is kept only in an `httpOnly`, `SameSite` cookie that scripts can't read; writes check the request origin |
| Password guessing | Sign-in and reset are rate-limited (blocked after 10 tries) |
| Finding out which emails have accounts | "Forgot password" always gives the same answer; sign-in errors are generic |
| Reset link stolen from the database | Only a SHA-256 hash of the link is stored; it expires in 30 minutes and works once |
| Old sessions after a password change | Changing the password signs out every other session |
| A customer seeing another customer's bills | Portal pages only ever query the signed-in customer's records; other IDs return "not found" |
| Staff changing setup they shouldn't | Every API route checks the role, and the UI hides controls the role can't use |
| Weak secret keys | The first setup replaces the example JWT secret with a random 256-bit key |
| Clickjacking and content sniffing | Security headers (Helmet on the API; strict headers and a content policy on the web app) |

---

## Architecture

```mermaid
flowchart LR
    subgraph Browser
        UI[React 18 + Vite<br/>Tailwind CSS]
        RQ[TanStack Query<br/>caching & paging]
        UI --- RQ
    end

    subgraph API["Express API (Node.js)"]
        RT[routes.js] --> MW[authenticate → authorize role → validate with zod]
        MW --> CT[module controllers]
        CT --> SV[services]
        SV --> PR[pricing engine]
        SV --> BL[billing engine]
        SV --> SF[subscription state machine]
        CR[node-cron<br/>daily 02:00] --> BL
        CT --> EM[Nodemailer<br/>console fallback]
    end

    DB[(PostgreSQL<br/>via Prisma)]

    RQ -- "/api (httpOnly cookie)" --> RT
    CT --> DB
    SV --> DB
```

| Layer | Technology | Why |
|---|---|---|
| Web app | React 18, Vite, Tailwind CSS, TanStack Query, React Router, Recharts | Fast development, cached data, code split per page |
| API | Node.js 20+, Express, zod | One language across the project; every request is validated |
| Database | PostgreSQL + Prisma | Exact money types, fast totals for reports, unique rules that prevent double billing |
| Jobs | node-cron | The daily billing run |
| Email | Nodemailer | Invoices and password resets; prints to the console if no mail server is set |
| Local DB | embedded-postgres | Runs a database with no install for `run.bat` |

The database has 17 tables: users, customers, products, variants, taxes, plans, discounts, quotation templates and lines, subscriptions, subscription lines and events, invoices, invoice lines, payments and document-number sequences. See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the full model.

---

## Project structure

```
├── run.bat                      One-click setup and start (Windows)
├── server/                      Express API
│   ├── prisma/
│   │   ├── schema.prisma        Data model (17 tables)
│   │   ├── seed.js              Demo data (and SEED_SCALE bulk data)
│   │   └── catalog.js           The service catalog
│   ├── scripts/                 Database setup and built-in PostgreSQL
│   └── src/
│       ├── server.js, app.js    Express app, security headers, errors
│       ├── routes.js            Mounts every module under /api
│       ├── middleware/          Auth, role checks, validation, errors
│       ├── modules/<name>/      *.routes.js (URL, role, validation) + *.controller.js
│       ├── services/            Pricing, billing, subscription flow (+ tests)
│       ├── jobs/scheduler.js    Daily billing run
│       └── lib/                 Dates, money, email, rate limit, numbering
├── client/                      React web app
│   └── src/
│       ├── App.jsx              Page routes per role
│       ├── api/endpoints.js     Every API call the app makes
│       ├── pages/               auth/, admin/ (setup), ops/ (staff), portal/ (customer)
│       └── components/          ui/ design system, layout/, brand/, ops/
└── docs/
    ├── API.md                   Every endpoint, role and payload
    ├── ARCHITECTURE.md          Data model, billing rules, risks
    ├── DESIGN.md                Design rules
    └── screenshots/             Images used in this README
```

---

## Configuration

Settings live in `server/.env` (copied from `server/.env.example` on first run).

| Variable | Default | Purpose |
|---|---|---|
| `DATABASE_URL` | set by `run.bat` | PostgreSQL connection string |
| `JWT_SECRET` | random, generated on setup | Signs login sessions |
| `JWT_EXPIRES_IN` | `8h` | How long a sign-in lasts |
| `CLIENT_URL` | `http://localhost:5173` | Used in email links and the origin check |
| `CURRENCY` | `INR` | Currency for amounts (web app: `VITE_CURRENCY` in `client/.env`) |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_USER`, `SMTP_PASS` | empty | Mail server. Leave empty to print emails to the console |
| `MAIL_FROM` | `Brightloop <no-reply@brightloop.dev>` | Sender address |
| `BILLING_CRON` | `0 2 * * *` | When the daily billing run happens; `false` turns it off |

To send real emails with Gmail, use `SMTP_HOST=smtp.gmail.com`, `SMTP_PORT=465`, `SMTP_SECURE=true` and a 16-character Google app password.

---

## Tests and performance

```bash
cd server
npm test
```

12 tests cover the pricing engine (variant prices, line tax, plan fees, product and subscription discounts, expired and used-up discounts) and the subscription lifecycle (normal path, blocked moves, plan rules, expired and empty quotations).

To check that pages stay fast with a large book of business, load 5,000 extra subscriptions:

```bash
SEED_SCALE=5000 npm run db:seed
```

Lists are paged on the server (up to 100 rows), use indexes on every filter, and reports are calculated in SQL.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `Node.js is not installed` | Install Node.js LTS from [nodejs.org](https://nodejs.org) and run `run.bat` again |
| `Authentication failed` during setup | Your own PostgreSQL on port 5432 uses a different password. Put the right one in `DATABASE_URL` in `server/.env`, or stop that PostgreSQL so the built-in one is used |
| A port is already in use | `run.bat` closes old Brightloop windows on ports 4000, 5173 and 5433 automatically. If something else uses those ports, close it first |
| Password reset email never arrives | With no `SMTP_HOST` set, emails are printed in the **Brightloop server** window — copy the link from there |
| You want a clean start | Run `run.bat reset` |

---

## More documentation

- [API reference](docs/API.md) — every endpoint, the role it needs, and the data it takes and returns
- [Architecture and billing rules](docs/ARCHITECTURE.md) — the data model and the problems the design prevents
- [Design rules](docs/DESIGN.md) — the visual language used across the app

<div align="center">
<br>
Built for the <b>Odoo Hackathon</b>.
</div>
