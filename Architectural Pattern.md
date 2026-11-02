# MVC Architecture — Hungry_JU

> Backend stack: **Node.js + Express**
> This page documents the architectural pattern used for the Hungry_JU backend, how the codebase is organized, and how a request flows through the system. Paste this file's content into the `Architecture` (or `MVC-Architecture`) page of the GitHub Wiki.

---

## 1. Why MVC

Hungry_JU is being built by a 6-person student team on a one/two-semester timeline (see SRS §2.4 Constraints), across several distinct feature modules — Accounts, Vendor/Menu, Ordering, Delivery, Tracking, Payment (Phase 2), and Admin. MVC (**Model–View–Controller**) was chosen because it:

- **Separates concerns** so multiple team members can work on different modules (e.g., one person on Vendor, another on Delivery) without merge conflicts in the same files.
- **Keeps business logic out of route files**, making concurrency-critical flows like `UC-02: Accept Delivery Request` testable in isolation.
- **Maps cleanly onto our REST API** — since Hungry_JU's "View" is JSON returned to a separate frontend (web/mobile client) rather than server-rendered HTML, we use an **MVC-as-API (Model–View–Controller, View = JSON serializer)** variant, which is the standard adaptation of MVC for Express APIs.
- Is well documented and easy to onboard new contributors to, which matters given the team is learning as they build.

---

## 1.1 Why MVC (and not Clean Architecture)

Clean Architecture was considered and is a legitimate choice — but MVC fits this project's constraints better, for four concrete reasons:

**1. Team size and experience level.**
Clean Architecture asks every contributor to work across several strict layers per feature — entities, use-case/interactor, repository interface + implementation, controller, presenter/DTO — often 5–6 files for one endpoint. With 6 students on a one/two-semester timeline (SRS §2.4), that overhead slows down a team that is still learning the domain and the framework at the same time. MVC needs 3 files per feature (route → controller → service/model), which is enough separation without the ceremony.

**2. Framework fit.**
Express is not framework-agnostic by design the way Clean Architecture assumes — the whole point of Clean Architecture is to keep business logic independent of the framework/DB so either can be swapped later. Hungry_JU has no requirement to swap Express for another framework or MongoDB/Postgres for another DB mid-project; the SRS constraints (§2.4) are about shipping a scoped MVP on zero budget, not about long-term framework portability. Paying the abstraction cost of repository interfaces and dependency inversion buys us something we don't need.

**3. Speed to a gradeable, working MVP.**
The SRS's own phased roadmap (§12.3) and "scope control for 6 people" framing prioritize a working COD-direct MVP over architectural purity. MVC lets each teammate own a vertical slice (e.g., Delivery: route + controller + service + model) and ship it independently, which matches how the module boundaries in §2.1 (FR-A through FR-G) are already split.

**4. Still testable where it matters.**
The concern Clean Architecture solves — "can I unit-test business logic without hitting Express or the DB?" — is already handled here by keeping business rules in the **service layer** (see §6, `delivery.service.js`) instead of the controller. Services take plain arguments and return plain data, so they're mockable in tests without needing full Clean Architecture layering.

**Where Clean Architecture would have won:** if Hungry_JU were a longer-lived product with a dedicated team maintaining it for years, needing to swap infrastructure (e.g., moving off MongoDB, adding a second frontend with different needs), or requiring strict enforcement that business rules never leak into framework code, Clean Architecture's stricter boundaries would pay for themselves. For a 6-person, one-to-two-semester university MVP, that cost outweighs the benefit.

### Summary comparison

| | MVC (chosen) | Clean Architecture |
|---|---|---|
| Files per feature | ~3 (route, controller, service/model) | ~5–6 (entity, use case, repository interface + impl, controller, presenter) |
| Learning curve for a student team | Low — idiomatic Express pattern, widely documented | Higher — requires understanding dependency inversion, ports/adapters |
| Speed to MVP | Faster | Slower (more upfront structure) |
| Framework/DB independence | Low (fine — not a project requirement) | High (valuable only if swapping infra is expected) |
| Testability of business logic | Good, if logic stays in the service layer (enforced by convention) | Excellent, enforced by the architecture itself |
| Best fit | Small-to-medium apps, tight timelines, small teams | Long-lived systems, large teams, infra likely to change |

---

## 2. High-Level Request Flow

```mermaid
sequenceDiagram
    participant Client as Client (Student/Vendor/Rider App)
    participant Route as Route
    participant MW as Middleware (auth, validation)
    participant Ctrl as Controller
    participant Svc as Service (business logic)
    participant Model as Model (Mongoose/Sequelize)
    participant DB as Database

    Client->>Route: HTTP request (e.g. POST /api/orders)
    Route->>MW: authenticate + validate payload
    MW->>Ctrl: pass to controller
    Ctrl->>Svc: call service method
    Svc->>Model: query / mutate data
    Model->>DB: SQL/NoSQL operation
    DB-->>Model: result
    Model-->>Svc: data
    Svc-->>Ctrl: processed result
    Ctrl-->>Client: JSON response (the "View")
```

**Key principle:** Controllers stay thin. They parse the request, call a service, and shape the response. All business rules (order validation, atomic delivery-assignment, cancellation eligibility) live in the **service layer**, not the controller or the route.

---

## 3. Folder Structure

```
hungry_ju-backend/
├── src/
│   ├── config/              # env, DB connection, constants
│   │   ├── db.js
│   │   └── env.js
│   │
│   ├── models/               # Mongoose/Sequelize schemas — one file per entity
│   │   ├── User.js
│   │   ├── StudentProfile.js
│   │   ├── Shop.js
│   │   ├── MenuItem.js
│   │   ├── Cart.js
│   │   ├── Order.js
│   │   ├── OrderItem.js
│   │   ├── Delivery.js
│   │   ├── Payment.js
│   │   └── Rating.js
│   │
│   ├── controllers/          # Thin: parse req → call service → send res
│   │   ├── auth.controller.js
│   │   ├── vendor.controller.js
│   │   ├── menu.controller.js
│   │   ├── order.controller.js
│   │   ├── delivery.controller.js
│   │   ├── tracking.controller.js
│   │   └── admin.controller.js
│   │
│   ├── services/              # Business logic (the "muscle" of the app)
│   │   ├── auth.service.js
│   │   ├── order.service.js       # e.g. UC-01 Place Order, UC-03 Cancel Order
│   │   ├── delivery.service.js    # e.g. UC-02 Accept Delivery (atomic update)
│   │   └── notification.service.js
│   │
│   ├── routes/                # Express routers — map HTTP verb+path → controller
│   │   ├── auth.routes.js
│   │   ├── vendor.routes.js
│   │   ├── order.routes.js
│   │   ├── delivery.routes.js
│   │   └── admin.routes.js
│   │
│   ├── middlewares/           # auth guard, role guard, validation, error handler
│   │   ├── authMiddleware.js
│   │   ├── roleMiddleware.js
│   │   ├── validate.js
│   │   └── errorHandler.js
│   │
│   ├── views/                 # "View" layer = response serializers/DTOs (JSON shaping)
│   │   ├── order.view.js
│   │   └── menu.view.js
│   │
│   ├── sockets/               # Real-time channel (Socket.IO) for tracking/notifications
│   │   └── tracking.socket.js
│   │
│   ├── utils/                 # helpers: idempotency keys, PIN generation, etc.
│   ├── app.js                 # Express app setup, middleware registration
│   └── server.js              # entry point — starts HTTP + socket server
│
├── tests/
├── .env
└── package.json
```

---

## 4. Layer Responsibilities

| Layer | Responsibility | Should NOT contain |
|---|---|---|
| **Route** | Declares `METHOD /path` → middleware chain → controller. No logic. | Business rules, DB calls |
| **Middleware** | Auth/session checks, role guards (student/vendor/rider/admin), request validation, centralized error handling | Business rules |
| **Controller** | Reads `req`, calls the right service method(s), maps result → HTTP response/status code | Direct DB queries, complex conditionals |
| **Service** | All business logic: validation rules, MoSCoW business rules (e.g. BR-06, BR-11), atomic operations, orchestration across multiple models | HTTP-specific code (`req`/`res`) |
| **Model** | Schema definition, field-level validation, DB indexes, relationships (per SRS §7 ERD) | Business logic that spans multiple entities |
| **View** (serializer) | Shapes the JSON sent back to clients (e.g. hides internal fields, formats currency/timestamps) | DB queries |

---

## 5. Example: `UC-01 Place Food Order`

**Route** (`src/routes/order.routes.js`)
```js
router.post('/orders', authenticate, validate(placeOrderSchema), orderController.placeOrder);
```

**Controller** (`src/controllers/order.controller.js`)
```js
exports.placeOrder = async (req, res, next) => {
  try {
    const order = await orderService.placeOrder(req.user.id, req.body);
    return res.status(201).json(orderView.toJSON(order));
  } catch (err) {
    next(err); // handled by centralized errorHandler middleware
  }
};
```

**Service** (`src/services/order.service.js`) — implements the SRS main/alternate/exception flows:
```js
exports.placeOrder = async (studentId, { cartId, hall, room, note, idempotencyKey }) => {
  // A1: re-validate vendor open + item availability + price
  // E1: idempotency check to avoid duplicate orders on network retry
  // creates Order with status = "Placed", starts vendor-acceptance timer (BR-11)
  // ...
};
```

**Model** (`src/models/Order.js`)
```js
const orderSchema = new Schema({
  student: { type: Schema.Types.ObjectId, ref: 'User', required: true },
  shop: { type: Schema.Types.ObjectId, ref: 'Shop', required: true },
  items: [orderItemSchema],
  status: { type: String, enum: ['Placed','Preparing','Ready','PickedUp','Delivered','Cancelled'], default: 'Placed' },
  deliveryHall: String,
  deliveryRoom: String,
  deliveryFee: Number,
  idempotencyKey: { type: String, unique: true }, // NFR-11: prevent duplicate orders
}, { timestamps: true });
```

---

## 6. Concurrency-Critical Example: `UC-02 Accept Delivery Request`

This is the one flow where the **service layer must guarantee atomicity** — exactly one rider can accept an order, even with simultaneous requests.

```js
// src/services/delivery.service.js
exports.acceptDelivery = async (riderId, orderId) => {
  const order = await Order.findOneAndUpdate(
    { _id: orderId, status: 'Available', rider: null },   // condition
    { $set: { status: 'Assigned', rider: riderId } },      // atomic update
    { new: true }
  );

  if (!order) {
    throw new ConflictError('This order was just accepted by another partner.');
  }

  await notificationService.notify(order.student, 'Rider is delivering your order');
  return order;
};
```

Placing this atomic `findOneAndUpdate` inside the **service** (not the controller) keeps the concurrency guarantee in one tested, reusable place, matching the acceptance criteria in SRS §4 UC-02.

---

## 7. Module → MVC Mapping

| SRS Module | Controller | Service | Key Models |
|---|---|---|---|
| FR-A Accounts & Auth | `auth.controller.js` | `auth.service.js` | `User`, `StudentProfile` |
| FR-B Vendor & Menu | `vendor.controller.js`, `menu.controller.js` | `vendor.service.js` | `Shop`, `MenuItem` |
| FR-C Discovery & Ordering | `order.controller.js` | `order.service.js` | `Cart`, `Order`, `OrderItem` |
| FR-D Delivery | `delivery.controller.js` | `delivery.service.js` | `Delivery` |
| FR-E Tracking & Notifications | `tracking.controller.js` + `sockets/` | `notification.service.js` | — (real-time, not persisted) |
| FR-F Payment (Phase 2) | `payment.controller.js` | `payment.service.js` | `Payment`, `PayoutSplit` |
| FR-G Administration | `admin.controller.js` | `admin.service.js` | all (read/moderate) |

---

## 8. Conventions

- **Naming:** `entity.controller.js`, `entity.service.js`, `Entity.js` (PascalCase for models, camelCase for files otherwise).
- **One responsibility per service function** — e.g. `order.service.js` has separate functions for `placeOrder`, `cancelOrder`, `getOrderHistory` rather than one giant function.
- **Errors** are thrown as typed errors (`NotFoundError`, `ConflictError`, `ValidationError`) in the service layer and translated to HTTP status codes only in `middlewares/errorHandler.js` — controllers never write `res.status(4xx)` by hand except for the success path.
- **Real-time (Socket.IO)** events are emitted from the service layer after a DB write succeeds (e.g., after `acceptDelivery` commits), never from the controller directly.

---

*Maintained by the Hungry_JU Project Team, Jahangirnagar University:*

1. [Md. Kobir Hossain](https://github.com/Kabir21Hossain) `(MKH)`
2. [Md. Shihab Hossen](https://github.com/shihab1010) `(MSH)`
3. [Farhan Fuad](https://github.com/farhanfuad02) `(FF)`
4. [Sanjida Akter Akhi](https://github.com/390-akhi) `(SAA)`
5. [Kashfia Tabassum Surovi](https://github.com/kashfiasurovi392) `(KTS)`
6. [Humaira Sadia Orin](https://github.com/HumairaSadia) `(HSO)`
