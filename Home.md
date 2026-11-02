<div align="center">

# 🍛 Welcome to the Hungry_JU Campus Food Delivery System

![Frontend](https://img.shields.io/badge/Frontend-Next.js%20App%20Router-212121?style=for-the-badge)
![Auth](https://img.shields.io/badge/Auth-Better%20Auth-2E9E5B?style=for-the-badge)
![Database](https://img.shields.io/badge/Database-MongoDB-0B5D3B?style=for-the-badge)
![Language](https://img.shields.io/badge/Language-JavaScript%20Only-F26B1D?style=for-the-badge)
![Roles](https://img.shields.io/badge/Roles-Student%20%7C%20Shop%20Owner%20%7C%20Rider%20%7C%20Admin-212121?style=for-the-badge)

</div>

---

# 👥 1. Team and Title Details


Batch 51, Department of Computer Science & Engineering, Jahangirnagar University, Bangladesh


## Team Members:

1. [Md. Kobir Hossain](https://github.com/Kabir21Hossain) `(MKH)`-346
2. [Md. Shihab Hossen](https://github.com/shihab1010)`(MSH)`-352
3. [Farhan Fuad](https://github.com/farhanfuad02) `(FF)`-358
4. [Sanjida Akter Akhi](https://github.com/390-akhi) `(SAA)`-390
5. [Kashfia Tabassum Surovi](https://github.com/kashfiasurovi392) `(KTS)`-392
6. [Humaira Sadia Orin](https://github.com/HumairaSadia) `(HSO)`-393

---

# 📖 2. Overview of the Project

## 🍽️ The Story

Hungry_JU is a polished, responsive campus food-ordering and student-delivery platform. Four kinds of people use it, and each gets their own layout and navigation:

- **Students / customers** browse campus shops, order food, pay, and track the delivery.
- **Shop owners** manage their menu, accept orders, and mark food ready for pickup.
- **Riders** claim ready orders, collect them from the shop, and hand them over to the student.
- **Admins** approve shops, manage users, review payments and payouts, and resolve disputes.

An order moves through a strict, server-controlled lifecycle. Two separate verification codes protect the two handovers (shop → rider and rider → student), so a rider can never mark an undelivered order as delivered. Money is tracked on an immutable ledger, and payments are verified honestly rather than assumed.

> The platform is built around one rule: **the server is the authority** for prices, order status, payments, wallet balances, rider assignment and verification codes. The client is never trusted for any of them.

## 📱 Target Platform

Responsive web application built with **Next.js (App Router)** and designed for screens from **320 px mobile up to 1440 px desktop**. Review checkpoints are 320 px, 768 px and 1440 px. The frontend is built first against mock service functions, then connected to the real backend. Frontend and backend are kept separate, so the same API can serve other clients later.

## 🎨 Visual Style

Calm, modern, card-based design with distinct layouts per role:

- **Palette & surfaces:** warm off-white and soft sage backgrounds, restrained gradients, glass-like cards, rounded corners, subtle shadows.
- **Interaction:** small hover scale/lift effects and accessible transitions (Motion for React), with reduced-motion support.
- **Theme:** light / dark / system theme through `next-themes`. The sign-in page uses a dark theme with green accents, and other screens stay consistent with it.
- **Components & icons:** HeroUI components on Tailwind CSS, Lucide React icons, Recharts for owner / rider / admin analytics.
- **Accessibility:** keyboard focus, readable contrast, and complete loading, empty, error, disabled and success states on every screen.

## 🔔 Feedback Style

Hungry_JU uses toasts (Sonner) and persistent in-app notifications for feedback. Toasts appear **only for meaningful events**:

| Event | Type | Message example |
|---|---|---|
| Successful sign-in | success | "Welcome back!" |
| Successful sign-up | success | "Account created successfully. Please sign in." |
| Sign-in failure | error | "Invalid email or password." |
| Sign-up failure | error | Specific validation/server message |
| Sign-out | info (optional) | "Signed out successfully." |
| Network / unexpected error | error | "Something went wrong. Please try again." |

No toast is shown when simply selecting a role, navigating between public pages, or loading the home page. Important asynchronous events (order accepted, rider assigned, payment verified and so on) are saved as notifications and survive a refresh or re-login.

## 🧰 Technology Stack

| Layer | Technology |
|---|---|
| Architecture style | MVC with service and repository modules |
| Frontend | Next.js App Router, React, JavaScript (ES modules, no TypeScript) |
| UI | HeroUI, Tailwind CSS, Lucide React, Motion for React, Recharts, next-themes, Sonner |
| Data & forms | TanStack Query, React Hook Form + Zod + `@hookform/resolvers`, `clsx` + `tailwind-merge` |
| Authentication | Better Auth sessions with the MongoDB adapter (no custom JWT system) |
| Database | MongoDB (Atlas) with Mongoose application models |
| Backend | Node.js + Express.js API, Zod request validation |
| Planned / optional | Redis, Socket.IO, BullMQ, Winston or Pino, Helmet + CORS + rate limiting, Swagger/OpenAPI |
| Integrations | bKash (manual verification for now), Cloudinary, Firebase Cloud Messaging, Nodemailer |
| Testing | Jest + Supertest (backend), Playwright + React Testing Library (UI / end-to-end) |
| Tooling & hosting | npm, ESLint + Prettier, GitHub Actions, Vercel, Render / Railway, MongoDB Atlas |

---

# 🗺️ 3. Project Flow — Screens and Navigation

## 3.1 Screen Inventory

| # | Screen | Purpose |
|---|---|---|
| S01 | Home (public) | Public landing page. Anyone can view it, logged in or not. |
| S02 | Sign In | Campus email/username + password. Never auto-logs in from a role click. |
| S03 | Sign Up | Role selection first, then a form whose fields change with the chosen role. |
| S04 | Verify Email | Email verification through Better Auth. |
| S05 | Forgot / Reset Password | Generic response, short-lived single-use reset link. |
| S06 | Student Home | Shop discovery for students (`/student/home`). |
| S07 | Search & Filters | Search shops and menu items, filter drawer. |
| S08 | Shop & Menu | One shop's profile, rating, and menu items. |
| S09 | Cart | Line items and totals (single-shop cart is the simpler, safer first release). |
| S10 | Checkout & Payment | Delivery address, note, and the two bKash payment references. |
| S11 | My Orders | Student order history. |
| S12 | Order Detail / Tracking | Live status stepper, rider card, delivery code. |
| S13 | Rate Shop & Rider | One rating per order. |
| S14 | Shop Owner Dashboard | Overview and analytics (`/shop-owner/dashboard`). |
| S15 | Menu Management | Create, edit and delete menu items for the owner's own shop. |
| S16 | Shop Order Queue | Accept, reject, start preparing, mark ready, show the pickup code. |
| S17 | Shop Earnings | Shop proceeds and ledger view. |
| S18 | Available Orders (Rider) | Eligible ready orders the rider can claim (`/rider/available-orders`). |
| S19 | Active Delivery (Rider) | Pickup code entry, delivery code entry, status advance. |
| S20 | Rider Earnings & Payouts | Pending/available balance, ledger, payout requests. |
| S21 | Admin Overview | Platform volume and analytics (`/admin/overview`). |
| S22 | Shop Approvals | Review shop applications. |
| S23 | User Management | Search users, suspend/reactivate, approved role changes. |
| S24 | Payment Review | Verify or reject submitted bKash references. |
| S25 | Payout Queue | Approve, reject, and mark rider payouts paid. |
| S26 | Disputes & Ledger Audit | Resolve disputes and audit the escrow ledger. |
| S27 | Notifications | Paginated persistent notification feed, unread count. |
| S28 | Profile & Settings | Editable profile, photo upload, theme, sign out. |

## 3.2 Flow Diagram

### System context

```mermaid
flowchart TB
    U["Student / Shop Owner / Rider / Admin"]
    W["Next.js Frontend"]
    P["proxy.js Early Route Guard"]
    A["Better Auth Session API"]
    DB[("MongoDB Atlas")]
    API["Express API"]
    C["Controllers"]
    S["Business Services"]
    M["Mongoose Models"]
    R[("Redis - optional")]
    RT["Socket.IO - optional"]
    PAY["bKash Adapter"]
    IMG["Cloudinary"]
    NOTIF["Email / Push Notifications"]

    U --> W
    W --> P
    W --> A
    A --> DB
    W --> API
    API --> C
    C --> S
    S --> M
    M --> DB
    S --> R
    S --> RT
    S --> PAY
    S --> IMG
    S --> NOTIF
```

### Order lifecycle

```mermaid
flowchart LR
    A["pending_shop_acceptance"] --> B["accepted"]
    B --> C["preparing"]
    C --> D["ready_for_pickup"]
    D --> E["rider_assigned"]
    E --> F["picked_up"]
    F --> G["delivered"]
    A --> X1["rejected"]
    A --> X2["cancelled"]
    B --> X2
```

## 3.3 Flow Narrative

1. **Entry:** The Home page is public. Every other page requires authentication, and an unauthenticated visitor is redirected to Sign In.
2. **Authentication loop:** Sign In ↔ Sign Up ↔ Verify ↔ Forgot Password. After a successful sign-up the user is sent to Sign In (no auto-login). After a successful sign-in the user lands on Home, and the header then shows only the single role of that account.
3. **Student loop:** Home → Search → Shop & Menu → Cart → Checkout (two payment references) → Order Detail / Tracking → Rate → My Orders.
4. **Shop owner loop:** Order Queue → Accept / Reject → Preparing → Ready for pickup (pickup code issued) → rider collects → Earnings.
5. **Rider loop:** Available Orders → Claim → Active Delivery → verify pickup code → verify delivery code → Earnings & Payouts.
6. **Admin loop:** Shop Approvals, User Management, Payment Review, Payout Queue, Disputes, and Ledger Audit.
7. **Shared:** Notifications and Profile are reachable from the persistent header on every post-login screen. Profile → Sign Out → Sign In.

## 3.4 Request Flow

1. The user interacts with a Next.js page.
2. The page calls a frontend service function. It never touches MongoDB from the browser.
3. The service calls a backend endpoint (or a mock implementation during frontend-only development).
4. The backend authenticates the session, then authorizes the role and the specific resource.
5. The controller validates the request and calls a service.
6. The service applies the business rule and uses models/repositories to reach MongoDB.
7. The controller returns a consistent response envelope.
8. TanStack Query updates the UI cache and the interface shows success or error feedback.

---

# 🎨 4. User Interface — Screen Details, Visual Changes & Feedback

Each key screen below describes layout regions, states and interactions, so one Figma frame can be produced per screen. Where the project's documents leave a detail open, the screen follows the documented rule and does not invent behaviour.

## S02 — Sign In

- **Layout:** Campus Email / Username field, Password field with show/hide toggle, "Forgot your password?" link, full-width **Sign In** button, and a link at the bottom: *"Don't have a Hungry_JU account? Choose role and register"* (goes to Sign Up).
- **Removed on purpose:** the old "Instant Demo Role Sign-In" buttons. They caused fake logins and automatic redirects. Role is decided only by the authenticated account.
- **Visual changes:** dark theme with green accents, inline error on invalid credentials, spinner while authenticating.
- **Feedback:** success toast "Welcome back!" then redirect to Home. Error toast "Invalid email or password." on failure.

## S03 — Sign Up

- **Layout:** Step 1 shows role cards for **Student**, **Shop Owner** and **Rider**. The form stays unusable until one is chosen. Step 2 is a dynamic form.
- **Common fields:** Full Name, Campus Email, Username, Password, Confirm Password, Phone Number.
- **Role-specific fields:**

| Role | Extra fields |
|---|---|
| Student | Student ID, Hall / Dormitory Name, Room Number |
| Shop Owner | Shop Name, Shop Location / Stall Number, Shop Category |
| Rider | Vehicle Type (Bicycle / Motorcycle), License Number (if applicable), Preferred Delivery Zones |

- **Admin accounts:** never self-selectable. Admin is created only through a deliberate, owner-controlled bootstrap process. Shop owner and rider privileges take effect only after the approval/verification flow.
- **Visual changes:** fields change according to the selected role. Validation errors show inline.
- **Feedback:** after success, the toast "Account created successfully. Please sign in." appears and the user goes to Sign In. The user is not auto-logged in.

## Header & Navigation (all post-login screens)

- **Layout:** logo + "Hungry_JU", navigation links (e.g., Browse Shops), notification bell, theme toggle, and an auth area.
- **Auth area:** "Sign In" button when logged out. When logged in, an avatar/name dropdown shows the **single role** of the current user, a link to that role's dashboard, and Sign Out.
- **Mobile:** an accessible navigation drawer. Dashboards use a mobile sidebar drawer.
- **Rule:** the header never shows multiple role options. Hiding a button is never the security control.

## S06–S08 — Student Discovery, Search & Shop Menu

- **Layout:** shop discovery with search, a filter drawer, shop cards, and a shop page with menu items.
- **Visual changes:** skeleton loading, an empty-state message when nothing matches, and unavailable items shown as disabled.
- **Data:** server-side pagination for long lists, with TanStack Query caching.
- **Feedback:** inline error and retry states for network failures.

## S09–S10 — Cart & Checkout

- **Layout:** cart lines with quantity steppers and a totals card. Checkout collects the delivery address (hall/room), an optional note, and two payment sections: the food amount payable to the shop, and the delivery + platform charge payable to the platform. Each has its own reference field.
- **Visual changes:** prices are re-read from the server at checkout. If anything changed, the student must confirm the new totals.
- **Honest payment states:** a submitted reference shows as **Pending verification**, never as paid.
- **Feedback:** specific error messages for failed checkout rules, with the cart preserved.

## S12 — Order Detail / Tracking

- **Layout:** status stepper from *pending_shop_acceptance* to *delivered* with timestamps, a rider card once assigned, payment status for both obligations, and the student's **delivery code** (shown only to the owning student).
- **Visual changes:** the current step is highlighted and completed steps are checked. Cancelled/rejected orders show a terminal state.
- **Feedback:** a persistent notification on each status change. Live updates use realtime infrastructure only if it exists. Otherwise the page refetches.

## S14–S17 — Shop Owner Screens

- **Layout:** dashboard with Recharts analytics, menu management (add, edit, delete, availability), an order queue with filters, and an earnings page.
- **Order queue actions:** Accept / Reject (reason required) / Start preparing / Mark ready. The **shop handover (pickup) code** is shown only to the authorized shop owner.
- **Visual changes:** the owner sees only their own shop's data.

## S18–S20 — Rider Screens

- **Layout:** available orders list, active delivery view, and earnings/payout page.
- **Available orders:** shows only what is needed to decide on a job. Pickup and delivery codes are never shown here.
- **Claim:** if another rider claims the job first, the rider sees a conflict message and the feed refreshes.
- **Active delivery:** the rider submits the shop's pickup code to confirm pickup, then the student's delivery code to confirm delivery. Camera/QR scanning loads lazily.
- **Payouts:** pending vs available balance, ledger history, and payout requests with the minimum policy shown.

## S21–S26 — Admin Screens

- **Layout:** overview with platform analytics, shop approvals, user management, payment review queue, payout queue, and disputes/ledger audit.
- **Payment review:** shows enough context to compare each reference against trusted merchant records, with Verify or Reject (reason required).
- **Sensitive actions:** require a reason and are audit-logged. Passwords, reset tokens and session tokens are never shown.

## S27–S28 — Notifications & Profile

- **Notifications:** paginated list, unread count, mark-one-read and mark-all-read. Users only see their own.
- **Profile:** editable allowed fields only, plus photo upload. Role, approval status, balance and email verification cannot be edited here.

---

# ⚙️ 5. Usage — Mechanics, Rules and Events

## 5.1 What Happens on Login

A successful sign-in:

1. Better Auth validates the credentials.
2. Better Auth creates a session persisted in MongoDB and sends a secure `HttpOnly` cookie.
3. The account's role and status are read from the server. Suspended or unapproved accounts are restricted.
4. The user is redirected to **Home**, and the header shows only that account's role.

Rules:

- No custom JWT access/refresh tokens, and no session token in `localStorage`, URLs or logs.
- Every protected server operation validates the live session. Missing or expired sessions return `401`. Authenticated but disallowed requests return `403`.
- Role is never taken from a form, query string, request body or local storage.

**Needed:** Better Auth configuration with the MongoDB adapter, session helpers, secure cookie and trusted-origin settings.

## 5.2 Route Protection and Authorization

| Route | Access |
|---|---|
| `/` (Home), `/signin`, `/signup` | Public |
| `/student/*` | Authenticated, role `student` |
| `/shop-owner/*` | Authenticated, role `shop_owner` |
| `/rider/*` | Authenticated, role `rider` |
| `/admin/*` | Authenticated, role `admin` |

A user opening another role's route is redirected to their own dashboard or home. `proxy.js` is only an early navigation guard. **Every page, route handler and API operation independently verifies the session, the role, and ownership of the specific resource.**

| Resource / action | Student | Shop owner | Rider | Admin |
|---|---|---|---|---|
| Public discovery / menu | Allow | Allow | Allow | Allow |
| Checkout and own orders | Own only | Deny | Deny | Audited support access only |
| Owner dashboard / menu | Deny | Own shop only | Deny | Admin tools only |
| Accept / prepare / ready orders | Deny | Own shop orders only | Deny | Audited support access only |
| Available / assigned deliveries | Deny | Deny | Eligible / assigned only | Admin tools only |
| Claim / pickup / deliver | Deny | Deny | Eligible / assigned only | Audited override only |
| Approvals, disputes, settings | Deny | Deny | Deny | Allow |
| Financial mutations | None directly | None directly | None directly | Server-controlled and audited only |

## 5.3 What Makes a "Legal" Order

The server re-validates everything when an order is placed:

1. The user is authenticated, active, and a student.
2. The cart is non-empty and every item belongs to the selected shop.
3. The shop is open and every item is active/orderable.
4. Every quantity is a positive integer within limits.
5. Prices are re-read from the database. The client's prices and totals are ignored.
6. A delivery address (hall and room) is provided.

If any rule fails, no order is created, the cart is preserved, and a specific message explains the problem.

On success the order is created with a snapshot of shop, item names, unit prices, quantities, fees and totals (in integer paisa), the status becomes `pending_shop_acceptance`, status history starts, and the shop owner and student are notified. Notifications fire only after the order is saved.

**Needed:** server rule engine, price-diff confirmation UI, idempotency so retries cannot create duplicate orders.

## 5.4 Order Lifecycle Events

```
pending_shop_acceptance → accepted → preparing → ready_for_pickup → rider_assigned → picked_up → delivered
```

Terminal and exception states: `rejected`, `cancelled`, `delivery_failed`, `refunded`.

Each transition:

- (a) is validated against the allowed-transition table and the actor's ownership
- (b) is timestamped and written to the status history and audit log
- (c) notifies every affected party (student, shop owner, rider)
- (d) uses an atomic conditional update that checks the expected current status

Illegal, repeated, skipped or backward transitions return `409 Conflict`. Generic status patches such as `{ "status": "delivered" }` are never accepted.

**Needed:** transition table, status history, idempotent retries, notification events after commit.

## 5.5 Rider Claim Mechanics (the Race)

When food is ready, the order is exposed to eligible riders. Claiming uses **one atomic conditional update** that matches an order still `ready_for_pickup` with no rider and assigns the rider in the same operation.

- Exactly one rider wins. Every other concurrent claim gets `409 Conflict` and the feed refreshes.
- The winner is bound to the order, and the student, shop owner and rider are notified.
- Rider eligibility, active status, availability and any active-job limit are enforced on the server.
- Claiming a job is **not** the same as picking it up.

## 5.6 Pickup and Delivery Codes

Two separate, never-interchangeable codes protect the two handovers:

| Code | Shown to | Submitted by | Moves order to |
|---|---|---|---|
| **Shop handover (pickup) code** | Authorized shop owner only | Assigned rider | `picked_up` |
| **Student delivery code** | Owning student (and the assigned rider at the right stage for comparison) | Assigned rider | `delivered` |

- Codes are generated with a cryptographically secure generator, stored only as hashes, short-lived, single-use, and rate-limited on failed attempts.
- Verification and the status change happen in one atomic, idempotent step.
- Codes never appear in public job lists, logs, URLs, analytics or general notifications.
- Only a correct delivery code marks an order delivered, so a rider cannot mark an undelivered order as delivered.

## 5.7 Payments (Two bKash Payments, Manual Verification)

Each order has two separate payment obligations:

| Payment | Paid by student to | Covers |
|---|---|---|
| A. Shop payment | The shop's configured bKash number | Food/order amount |
| B. Platform payment | The platform's configured bKash number | Delivery charge + platform charge |

Each has its own record and its own transaction reference. Money is stored as integer **paisa** in `BDT`.

- A reference the student submits is **a claim, not proof of payment**. It stays `pending_verification`.
- Until an official provider API is genuinely integrated, an authorized **admin** compares each reference with trusted merchant records and then verifies or rejects it (rejection requires a reason).
- Payment states: `not_submitted`, `pending_verification`, `verified`, `rejected`, `expired`, `refunded`.
- Duplicate references are blocked, and a payment cannot be verified twice or applied to another order.
- Mock payments work only when an explicit test-mode switch is on in non-production, are tagged as test, and are rejected in production. Test funds can never be paid out.
- bKash PINs and OTPs are never stored.

## 5.8 Ledger, Wallet and Rider Payouts

- Every wallet-affecting event is an **immutable, append-only ledger entry** with a unique idempotency key, signed integer amount, related order/payment/payout, actor and timestamp. Mistakes are corrected with compensating entries.
- Shop proceeds, rider earnings and platform revenue are kept separate. Pending funds are distinguished from available funds.
- Submitting a reference never credits a wallet. Verified payments and completed delivery post the right entries exactly once.
- Multi-document money movement uses MongoDB transactions where the deployment supports them. Otherwise an idempotent saga with reconciliation is used.
- A reconciliation report flags differences between cached balances and the ledger without rewriting history.
- The split of 85% shop / 12% rider / 3% platform and the cancellation percentages are **product rules awaiting approval**. They live in explicit configuration, not scattered constants.

**Rider payouts:**

- A rider sees only their own pending/available balances, ledger and payout history.
- A payout request must be at least **৳200 (20,000 paisa)** and no more than the available balance. Funds are reserved atomically at request time.
- Payout statuses: `requested`, `approved`, `rejected`, `processing`, `paid`, `failed`.
- An admin sends the money outside the app and marks it **paid only with a real reference**. Rejection or failure releases the reserved funds once, through a compensating entry.

## 5.9 Notifications and Email

- A central notification service saves notifications **before** any email is attempted, with idempotency keys so retries never duplicate them.
- Covered events include: order created, accepted/rejected/preparing/ready, rider assigned, pickup and delivery verified, payment submitted/verified/rejected, ledger events, payout requested/changed, and security changes (profile, email, password).
- Recipients come from trusted database records, never from the client.
- **Nodemailer** sends email through one reusable server-side service with escaped HTML and text templates. An email outbox with bounded retries means an email failure never rolls back an order transition. The app never claims delivery when email is not configured.
- When a rider picks an order up, **two separate emails** go out: one to the customer and one to the shop owner.
- Attachments are limited to an allowlist (for example generated receipts), with type and size checks. The app never becomes an arbitrary-recipient mail relay.
- Password reset and email verification use Better Auth's supported flows. The forgot-password response is generic, and reset tokens are short-lived and single-use.

## 5.10 Cancellation, Ratings and Disputes

- Cancellation is allowed only where policy permits. After pickup, ordinary cancellation cannot bypass support/refund handling. Cancellation percentages are pending product approval.
- After delivery, the student rates the shop and the rider once per order (one-rating-per-order rule).
- A student can open a dispute on an order. An admin reviews evidence and records a resolution, and the whole action is audit-logged.
- Repeated problem behaviour (strike rules and timeouts) follows policy that still needs final confirmation.

## 5.11 Profiles, Uploads and Admin Account Management

- Every role edits only allowed fields of its own profile. Role, approval status, balance, verification flags and internal IDs cannot be edited through the profile.
- Photo uploads check size, MIME type and real file signature, use random storage keys, reject remote URLs, and never serve executable SVG/HTML.
- Admin account tools: suspend/reactivate, approved role changes, verified email change, password reset through Better Auth, and audited shop ownership transfer.
- Safeguards: public signup never creates an admin, an admin cannot self-escalate or remove the last active admin, and sessions are revoked after sensitive changes. Passwords, hashes and tokens are never revealed.

---

# 📦 6. Assets

## Visual and UI Assets

| Asset | Where Used | Notes |
|---|---|---|
| Hungry_JU logo (full + icon-only mark) | Header, sign-in, favicon | Light and dark variants |
| Lucide React icon set | Global | One consistent stroke weight |
| Role cards (Student / Shop Owner / Rider) | Sign Up | Used for role selection |
| Order-status icons and stepper | Tracking, notifications | Includes a cancelled/rejected variant |
| Recharts charts | Owner, rider and admin dashboards | Loaded lazily where heavy |
| Shop banner and menu item photos | Shop cards, menu rows | Uploaded to Cloudinary, with a placeholder when missing |
| Avatar placeholders | Profiles, rider card | Neutral default |
| Empty-state and error illustrations | Lists, network failures | Encourage the next action |
| QR scanning / generation UI | Rider active delivery | Presentation layer only. Token validation stays on the server. |

## Data Assets — MongoDB Collections

Better Auth owns its own user, session, account and verification records. Hungry_JU adds these application collections:

| Collection | Purpose |
|---|---|
| `userProfiles` | App-only profile data and role, linked to the Better Auth user |
| `shops` | Shop details, owner, approval status, open/closed state, rating |
| `menuItems` | Items per shop with price, availability and preparation time |
| `orders` | Order snapshot, status, history, hashed codes, payment status |
| `payments` | Separate shop and platform payment records with references |
| `wallets` / `escrowLedger` | Balances and the append-only ledger |
| `qrTokens` | Purpose-specific, expiring, single-use verification tokens |
| `ratings` | One rating per order |
| `notifications` | Persistent per-user notifications |
| `shopApplications` / `riderProfiles` | Approval and eligibility data |
| `disputes` | Dispute evidence and resolution |
| `auditLogs` | Safe audit trail of sensitive actions |

Money is always stored as integer minor units (paisa). A non-destructive, repeatable seed command loads demo shops, menus, profiles and sample orders. It never inserts passwords or sessions by hand and never sends real email or payments.

## API Route Groups

| Group | Examples |
|---|---|
| Shops & menus | `GET /api/shops`, `GET /api/shops/:shopId/menu`, owner menu management |
| Orders | `POST /api/orders`, `GET /api/orders/:orderId`, accept / reject / ready |
| Rider | `GET /api/rider/jobs`, claim, verify pickup, verify delivery, earnings |
| Payments & wallet | submit shop/platform reference, `GET /api/wallet/me`, payout requests |
| Admin | payment verify/reject, payout approve/mark-paid, user suspend/reinstate, disputes, analytics |
| Notifications | list, unread count, mark-one-read, mark-all-read |
| Profile | read/update own profile, photo upload |

All responses use one consistent envelope with `success`, `data`, `error` and `meta`. Status codes follow `200`, `201`, `204`, `400`, `401`, `403`, `404`, `409`, `422`, `429` and `500`. Stack traces and secrets are never returned.

## Backend Layer Map

| Layer | Responsibility |
|---|---|
| Routes | Mount endpoints and apply authentication/role middleware |
| Controllers | Translate HTTP requests and responses |
| Repositories | User-scoped queries and atomic operations such as rider job claims |
| Services | Order state and policy, order codes, notifications, payments, wallet/ledger/payout, audit, email |
| Middleware | Better Auth sessions, roles, rate limits, HTTP errors |
| Serializers (View layer) | Role-aware response DTOs that expose only authorized fields |
| Persistence / indexes | MongoDB connection plus idempotency, ownership and workflow indexes |
| Tests | Isolated Node tests. Concurrency tests run on a disposable database. |

## Documentation and Testing Assets

- `docs/connection-audit.md`, `docs/route-authorization-matrix.md`, `docs/mongodb/` (collections, indexes, seed JSON) and `docs/api-examples/` (a request/response example for every implemented route).
- A safe Postman collection in `docs/api/` with placeholder values only.
- Tests cover cross-role and cross-user (IDOR) denial, competing rider claims, valid and invalid transitions, code verification, payment and ledger idempotency, payout limits, and notification/email recipients.

## Environment and Deployment

- **Variable names only (never values):** `NODE_ENV`, `MONGODB_URI`, `MONGODB_DB`, `BETTER_AUTH_SECRET`, `BETTER_AUTH_URL`, `NEXT_PUBLIC_APP_URL`, `EMAIL_FROM`, plus the email transport settings (`SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_USER`, `SMTP_PASS`, or `SENDMAIL_PATH` for a sendmail-compatible MTA on the backend host).
- `.env.example` holds placeholders only. Real `.env` files are never committed, and any exposed secret must be rotated.
- **Frontend:** Vercel. **Backend (optional separate service):** Render, Railway or a VPS. **Database:** MongoDB Atlas, with network access allowed for Vercel's changing IP addresses.
- When the frontend and API sit on separate domains, CORS must allow exact origins with credentials, and cookies need `SameSite=None; Secure` (or both apps can share one root domain).
- Seed command (run from `backend/`): `npm run seed`.
