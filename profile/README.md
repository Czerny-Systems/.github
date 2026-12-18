# Czerny Systems

**Custom software, built with clarity, reliability, and trust.**

Czerny Systems is a software company based in Derry, New Hampshire, founded by **Jerathel Czerny**, a full-stack software engineer with 7+ years of experience. We build software that makes life easier — not more complicated.

🌐 [https://www.czernysystems.com](https://www.czernysystems.com) · ✉️ czernysystems@gmail.com · 📍 Derry, New Hampshire

---

## Table of Contents

- [About](#about)
- [Services](#services)
- [Industries Served](#industries-served)
- [Flagship Projects](#flagship-projects)
  - [Omniscient PMS — Hotel Property Management](#omniscient-pms--hotel-property-management)
  - [Shippus SMS — Shipping Management System](#shippus-sms--shipping-management-system)
  - [Deyding — Faith-First Dating](#deyding--faith-first-dating)
- [How We Work](#how-we-work)
- [Technology](#technology)
- [Engineering Standards](#engineering-standards)
- [Contact](#contact)

---

## About

Czerny Systems was founded on a simple belief: technology should make life easier, not more complicated. Too much business software is built for the vendor's org chart instead of the people who use it every day — enterprise systems that take twelve clicks to check in a guest, spreadsheets holding a warehouse together, tools that don't talk to each other.

We build the opposite: focused, clean, pleasant software shaped around how a business actually operates, with the founder-engineer directly accountable for the result. No project-manager telephone game, no hand-offs into a queue — you talk to the person building your product.

Alongside client work, Czerny Systems builds its own flagship products for industries where off-the-shelf software fits poorly: hospitality, shipping and warehouse operations, and consumer platforms.

## Services

- **Custom web applications** — dashboards, client portals, internal tools, booking and operations platforms, and customer-facing web apps, designed around your workflow rather than a template.
- **Mobile apps** — iOS and Android applications, including companion apps for staff and customers who work away from a desk.
- **Cloud architecture** — system design, deployment, and scaling, from a first launch to high-concurrency workloads, with cost and reliability treated as design constraints from day one.
- **API and system integration** — connecting the tools your business already uses: payments, messaging, accounting, third-party platforms, and legacy systems that still hold critical data.
- **Workflow automation** — removing repetitive manual work from daily operations: intake, approvals, document generation, notifications, and reporting.
- **Industry-specific platforms** — purpose-built operational software such as hotel property management and shipping/warehouse workflow systems (see [Flagship Projects](#flagship-projects)).

Every engagement starts with understanding the business flow first — how work actually moves through your team — before a line of code is written.

## Industries Served

- **Independent hotels and hospitality** — property management built for small teams where one person may run the front desk, housekeeping, bookings, and the phone.
- **Shipping, warehousing, and fulfillment** — packaging, pallet, supply, and operator workflows with real-time visibility and accountability.
- **Healthcare startups** — secure, compliant-minded product builds where privacy and auditability are non-negotiable.
- **Staffing platforms** — matching, scheduling, and operations tooling.
- **Local service businesses** — practical systems that replace paper, spreadsheets, and disconnected apps.
- **Any business** whose off-the-shelf software doesn't fit how it actually operates.

## Flagship Projects

### Omniscient PMS — Hotel Property Management

Omniscient PMS is a modern hotel property management system (PMS) built for independent hotels — the properties enterprise systems like Opera were never designed for, and where a small team does every job. Its defining strength is a clean, calm, pleasant interface: hotel software staff actually enjoy looking at, without giving up depth underneath.

**What it covers:**

- **Front desk & reservations** — booking with real availability checks and double-booking protection, room assignment, check-in/check-out, walk-ins, cancellations, no-shows, and late check-out handling.
- **Rooms & housekeeping** — room inventory, status, and housekeeping workflows coordinated with the front desk in real time.
- **Folio & payments** — guest folios, charges, card payments and pre-auth holds through Stripe, refunds and voids, with idempotent payment handling so a retried request can never double-charge a guest.
- **Night audit** — end-of-day processing with protection against double-posting room charges.
- **Accounting** — accounts payable/receivable, cashier shifts, and financial reporting.
- **Staff & operations** — staff management, shifts and attendance, role-based permissions, and property-scoped data access so one property's data is never visible to another.
- **Guest experience** — loyalty, messaging, and guest records with sensitive fields encrypted at rest.
- **Reports & revenue** — operational and revenue reporting, rate plans.
- **Staff training** — built-in training modules that teach hotel staff the system lesson by lesson, audited against how the product actually behaves.

**Status:** in development and hardening ahead of pilot. Omniscient PMS is not yet live with hotels; it is being brought to completion — correctness, security, and training first — before it is marketed. We would rather ship a system a hotel can trust with its bookings and its money than ship early.

### Shippus SMS — Shipping Management System

Shippus SMS (Shipping Management System) is a production-grade shipping, packaging, pallet, and shipping-supply management platform designed to streamline warehouse, packaging, fulfillment, and shipping department workflows. It is a mobile-first Progressive Web App (PWA): installable on phones, tablets, and rugged warehouse devices, and equally at home on a desktop workstation.

**Vision:** the most intuitive and efficient shipping department operating platform possible — reducing paperwork, eliminating manual calculations, reducing operator mistakes, and improving traceability, accountability, and throughput while staying simple for warehouse operators.

**Core modules:**

- **Jobs** — active customer work orders with work order number, customer, part number, pieces per box, total quantity, lot, bin location, assigned operator, and open/closed status. Create, edit, close, and archive jobs.
- **Boxes** — individual packaged-box tracking (box number, quantity, weight, timestamp, operator) with automatic quantity- and weight-tolerance checks that flag underweight, overweight, and quantity-mismatch boxes.
- **Recap** — production recap generation with even/odd rows and automatically calculated grand totals for boxes, pieces, and weight. No manual maths.
- **Pallets** — pallet creation, box assignment, and total weight tracking, with pallet rows capturing part number, order quantity, box count, weight, location, and work order.
- **Shipping Supplies** — inventory tracking for tape, labels, cartons, stretch wrap, pallets, and packing material, with quantity, cost, location, and notes for visibility and cost monitoring.
- **Operators** — operator management and assignment with full accountability: administrators create, disable, and reassign operators, and operator activity is auditable.
- **Settings** — dark/light theme, quantity and weight tolerance configuration, and export/notification preferences.

**Architecture & security:**

- **Frontend:** React + TypeScript + Vite, CSS Modules, installable PWA with offline service worker and automatic updates.
- **Backend:** Node.js + Express + TypeScript, versioned APIs (`/v1/jobs`, `/v1/boxes`, `/v1/recaps`, `/v1/pallets`, `/v1/shipping-supplies`), with routes calling services — no business logic in controllers.
- **Database & auth:** PostgreSQL hosted by Supabase, Supabase Auth with JWT sessions, email/password login, session persistence, and password recovery. Authentication is required before access to any operational data.
- **Zero-trust security:** every request authenticated, short-lived tokens, and Supabase Row Level Security (RLS) policies isolating user data. Sensitive information never appears in logs, client-side code, or hardcoded values.
- **Real data, real logic:** no mock data, seed data, or placeholder records; all calculations are generated dynamically by algorithms, with no hardcoded values.
- **Real-time updates:** Supabase Realtime powers live job, box, pallet, and recap updates across devices.
- **Exports:** CSV for jobs, boxes, recaps, pallets, and supplies; XLSX for operational reports, recaps, and supply lists.
- **Testing standards:** unit, integration, functional, load, security, and regression testing (Vitest, React Testing Library) before release.

**Roadmap:** Phase 1 core shipping operations (jobs, boxes, recaps, pallets); Phase 2 inventory expansion and operator analytics; Phase 3 advanced automation (barcode scanning, label printing, warehouse dashboards); Phase 4 enterprise integrations (UPS, FedEx, DHL, ERP).

### Deyding — Faith-First Dating

Deyding is a faith-first dating app built for people who want shared faith at the centre of a relationship from the first conversation, not as a filter buried in a settings page. It is Czerny Systems' consumer-platform flagship, applying the same standards as our operational software — clean design, real authentication, and respect for user data — to a space that too often treats people as engagement metrics.

## How We Work

1. **Discovery first.** We learn your business flow — including on site when that helps — before proposing a solution. If you don't know exactly what you want, that's normal; helping you figure it out is part of the job.
2. **Clear scope and honest pricing.** What will be built, what it costs, and how long it takes, agreed in writing before development starts. No hidden fees, no surprise change orders.
3. **Direct access.** You work directly with the founder-engineer building your product, with fast, plain-English communication throughout.
4. **Built in the open.** Regular progress you can see and use, not a big reveal at the end.
5. **Launch and support.** Deployment, handover, training where needed, and post-launch support included — software is a relationship, not a delivery event.

## Technology

We choose boring, proven technology and use it well:

- **Frontend:** React, TypeScript, Vite, React Native / Expo, Progressive Web Apps
- **Backend:** Node.js, Express, Hono, REST APIs
- **Data:** PostgreSQL (including Neon and Supabase), Row Level Security, realtime subscriptions
- **Auth & security:** Supabase Auth, JWT sessions, Argon2 password hashing, AES-256-GCM encryption of sensitive fields, rate limiting
- **Payments:** Stripe — idempotent charges, pre-auth holds, refunds, and webhook handling done properly
- **Cloud:** modern cloud deployment with an eye on cost, observability, and graceful failure

## Engineering Standards

- **Correctness before speed.** Double-bookings, double charges, and double-posted charges are design failures, not bad luck. Idempotency, transactions, database constraints, and property/tenant-scoped data access are built in from the start.
- **Security as a feature.** Authenticated, authorised, and audited access; encryption of sensitive data; no secrets in code or logs.
- **Tested code.** Automated tests around money, bookings, permissions, and every workflow a client depends on.
- **Honest claims.** We don't invent testimonials, client results, uptime, or compliance badges. If a product is in development, we say so.
- **Clean, pleasant interfaces.** Software people use all day should be calm and clear. Aesthetics are a feature, not decoration.

## Contact

- 🌐 Website: [https://www.czernysystems.com](https://www.czernysystems.com)
- ✉️ Email: czernysystems@gmail.com
- 📍 Derry, New Hampshire

Start a project through the website, or reach out by email and tell us what you're trying to build — even if it's still just an idea.

---

*Czerny Systems — custom software, built with clarity, reliability, and trust.*
