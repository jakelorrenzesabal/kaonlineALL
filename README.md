# KaOnline — Multi-Role Online Food & Order Delivery System

[![Node.js](https://img.shields.io/badge/Node.js-18%2B%20%7C%2024.x-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![Angular](https://img.shields.io/badge/Angular-15.2-DD0031?logo=angular&logoColor=white)](https://angular.io/)
[![Express](https://img.shields.io/badge/Express-4.21-000000?logo=express&logoColor=white)](https://expressjs.com/)
[![Sequelize](https://img.shields.io/badge/Sequelize-6.x%20(MySQL%20%2F%20SQLite)-52B0E7?logo=sequelize&logoColor=white)](https://sequelize.org/)

> **Capstone Presenter:** Jake Lorrenze Sabal  
> **Course & Section:** `[Your Course & Section]`  
> **Project Title:** KaOnline — Multi-Role Online Food & Order Delivery Platform  
> **Repositories:**
> - Root / Docs: [`jakelorrenzesabal/kaonlineALL`](https://github.com/jakelorrenzesabal/kaonlineALL.git)
> - Backend API: [`jakelorrenzesabal/kaonline`](https://github.com/jakelorrenzesabal/kaonline.git)
> - Frontend SPA: [`jakelorrenzesabal/kaonlineFrontend`](https://github.com/jakelorrenzesabal/kaonlineFrontend.git)

---

## Table of Contents
1. [Project Overview](#1-project-overview)
2. [Features by Role](#2-features-by-role)
3. [Software Design & Architecture](#3-software-design--architecture)
   - [System Architecture Diagram](#system-architecture-diagram)
   - [Use Case Diagram](#use-case-diagram)
   - [Class Diagram](#class-diagram)
   - [Entity Relationship Diagram (ERD)](#entity-relationship-diagram-erd)
   - [Sequence Diagram](#sequence-diagram)
   - [Activity Diagram](#activity-diagram)
   - [OOP Principles & Design Patterns](#oop-principles--design-patterns)
4. [Technologies Used](#4-technologies-used)
5. [Project Structure](#5-project-structure)
6. [Installation & Setup Instructions](#6-installation--setup-instructions)
7. [Demo Accounts & API Endpoints](#7-demo-accounts--api-endpoints)
8. [Challenges, Fixes & Lessons Learned](#8-challenges-fixes--lessons-learned)
9. [Conclusion & Future Improvements](#9-conclusion--future-improvements)

---

## 1. Project Overview

### Problem Statement
Local food ordering often uses disconnected tools: customers lose track of order statuses, small restaurants face rigid menus and high fees, riders lack a clear queue of open delivery jobs, and admins struggle to oversee accounts and transactions in one place.

### Solution & Motivation
**KaOnline** brings all four stakeholders — **Customers**, **Restaurant Owners**, **Delivery Riders**, and **Administrators** — into one unified, role-based web application powered by a single RESTful API and a resilient dual-dialect database (MySQL 8 with automatic SQLite fallback).

### Project Objectives
- Connect customers, restaurants, riders, and admins through one seamless end-to-end order workflow.
- Enforce **Role-Based Access Control (RBAC)** using JWT access tokens, `HttpOnly` refresh cookies, and `bcryptjs` hashing.
- Prevent common ordering errors with server-side price recalculation, closed-store / sold-out checks, and rider queue locking.
- Provide practical outputs and reporting (**CSV order reports**, **printable receipts**, and **security activity audit logs**).
- Keep setup effortless with automatic MySQL/SQLite fallback and pre-seeded demo records.

### Scope
- **In Scope:** Account registration/login/reset, multi-role portals, restaurant & menu CRUD, multi-restaurant owner switching, cart & checkout (GCash/Card/COD), order cancellation, live status stepper, rider job claiming, admin KPIs, CSV export, printable receipts, and activity audit logs.
- **Out of Scope (Future Work):** Real payment gateway webhooks, live GPS map SDK, and WebSocket push notifications.

---

## 2. Features by Role

### Customer Marketplace
- Search restaurants by name, cuisine, or description and see live `Open` / `Closed` status.
- Filter menu items by category; `Sold Out` items are automatically blocked from ordering.
- Smart shopping cart prevents mixing items from different restaurants.
- Checkout with **Cash on Delivery (COD)**, **GCash / E-Wallet**, or **Credit/Debit Card** (totals are recalculated authoritatively on the backend).
- Order history, cancellation of `Pending` orders, live status tracker showing assigned rider, and **printable HTML/PDF receipt**.

### Restaurant Owner Portal
- Multi-restaurant switcher (`GET /restaurants/my-restaurants`) so owners can manage all their stores (demo owner manages all 3 seeded restaurants).
- **Create Your Restaurant** setup form for newly registered `Restaurant` accounts.
- Live incoming orders pipeline: `Pending` → `Confirmed` → `Preparing` → `Ready for Pickup` (or `Cancelled`).
- Full Menu Item CRUD with one-click **Available / Sold Out** toggle and storefront profile editing.

### Delivery Rider Portal
- **Available Orders Queue** shows only unassigned ready/preparing/confirmed orders (`riderAccountId: null`).
- One-click **Accept Delivery** binds the order to the rider and removes it from the open pool.
- Clear payment label distinguishing **Collect Cash (COD)** vs **Paid Online**.
- Update status from `Picked Up` → `Out for Delivery` → `Delivered` (auto-completes COD payment).

### Administrator Console
- KPI dashboard: **Total Platform Revenue** (excluding cancelled orders), **Total Orders**, **Registered Restaurants**, and **Active Riders**.
- Master order table with manual rider assignment and status overrides.
- **Export CSV Report** (`kaonline-orders-report-YYYY-MM-DD.csv`) for reporting and accounting.
- **Security & Activity Audit Logs** (`GET /accounts/activity-logs`) tracking logins, profile updates, and password resets.
- Full User Account CRUD with all roles (`Customer`, `Restaurant`, `Rider`, `Admin`, `Staff`, `User`) and titles (including `Chef`).

### Multi-Role Demo Switcher
- A top **KaOnline Portal Switcher** banner allows fast switching across roles during live presentations without triggering unauthorized API errors. Non-admin users clicking another role's tab see a clean prompt with a 1-click demo account switch button.

---

## 3. Software Design & Architecture

### System Architecture Diagram
*Source:* [`docs/uml/architecture_diagram.mmd`](docs/uml/architecture_diagram.mmd)

```mermaid
flowchart LR
    subgraph Client ["Presentation Layer (Angular 15 SPA - Port 4200)"]
        UI_Auth["Account Views\n(Login / Register / Reset)"]
        UI_Cust["Customer Marketplace\n(Search / Cart / Tracker / Receipt)"]
        UI_Rest["Restaurant Portal\n(Multi-Store / Orders / Menu CRUD)"]
        UI_Rider["Rider Dispatch\n(Job Queue / Deliveries)"]
        UI_Admin["Admin Console\n(KPIs / CSV / Audit Logs / Users)"]
        Guard["AuthGuard + JwtInterceptor + ErrorInterceptor"]
    end

    subgraph API ["Application Layer (Node.js + Express 4 - Port 4000)"]
        MW["Middleware\n(CORS, Joi Validate, JWT Authorize, Error Handler)"]
        Ctrl["Controllers\n(/accounts, /restaurants, /menu-items, /orders, /deliveries, /payments)"]
        Svc["Services (Business Logic)\n(Server Total Calc, RBAC, Status Sync, Activity Log)"]
        Docs["Swagger UI (/api-docs)"]
    end

    subgraph Data ["Persistence Layer (Sequelize ORM 6)"]
        MySQL[("MySQL 8\n(Primary DB)")]
        SQLite[("SQLite3\n(Auto Fallback)")]
    end

    Client -->|"REST JSON + Bearer JWT + HttpOnly Cookie"| MW
    MW --> Ctrl
    Ctrl --> Svc
    Svc --> MySQL
    Svc -.->|"Fallback if offline"| SQLite
    API --- Docs
```

### Use Case Diagram
*Source:* [`docs/uml/use_case_diagram.mmd`](docs/uml/use_case_diagram.mmd)

```mermaid
graph TD
    Customer(("Customer"))
    RestaurantOwner(("Restaurant Owner"))
    Rider(("Delivery Rider"))
    Admin(("System Admin"))

    subgraph KaOnline ["KaOnline Food & Order Delivery System Boundary"]
        UC_Auth["UC-1: Register & Authenticate Account"]
        UC_Profile["UC-2: Manage User Profile & Tokens"]
        UC_BrowseRes["UC-3: Browse Restaurants & Categories"]
        UC_SearchMenu["UC-4: Search & Filter Menu Items"]
        UC_ManageCart["UC-5: Manage Shopping Cart"]
        UC_Checkout["UC-6: Place Order & Checkout"]
        UC_Payment["UC-7: Process Payment (GCash/Card/COD)"]
        UC_TrackOrder["UC-8: Track Live Order & Print Receipt"]
        UC_ManageRestProfile["UC-9: Manage Restaurant Profile"]
        UC_ManageMenu["UC-10: Manage Menu Catalog & Availability"]
        UC_ManageOrders["UC-11: Process Incoming Orders & Status"]
        UC_ViewDeliveries["UC-12: View Available Delivery Requests"]
        UC_AcceptDelivery["UC-13: Accept & Assign Order Delivery"]
        UC_UpdateDeliveryStatus["UC-14: Update Transit & Delivery Progress"]
        UC_AdminUsers["UC-15: Manage Accounts & Role Permissions"]
        UC_AdminSystem["UC-16: Monitor KPIs, CSV Reports & Audit Logs"]
    end

    Customer --> UC_Auth & UC_Profile & UC_BrowseRes & UC_SearchMenu & UC_ManageCart & UC_Checkout & UC_Payment & UC_TrackOrder
    RestaurantOwner --> UC_Auth & UC_Profile & UC_ManageRestProfile & UC_ManageMenu & UC_ManageOrders
    Rider --> UC_Auth & UC_Profile & UC_ViewDeliveries & UC_AcceptDelivery & UC_UpdateDeliveryStatus
    Admin --> UC_Auth & UC_Profile & UC_AdminUsers & UC_AdminSystem & UC_ManageOrders & UC_UpdateDeliveryStatus
```

### Class Diagram
*Source:* [`docs/uml/class_diagram.mmd`](docs/uml/class_diagram.mmd)

```mermaid
classDiagram
    class Role {
        <<enumeration>>
        Admin
        Restaurant
        Rider
        Customer
        Staff
        User
    }
    class Account {
        +int AccountId
        +string title
        +string firstName
        +string lastName
        +string email
        +string passwordHash
        +Role role
        +DateTime verified
        +isVerified() boolean
    }
    class RefreshToken {
        +int refreshTokenId
        +int AccountId
        +string token
        +DateTime expires
        +DateTime revoked
        +isExpired() boolean
        +isActive() boolean
    }
    class Preferences {
        +int preferenceId
        +int AccountId
        +string theme
        +boolean notifications
        +string language
    }
    class ActivityLog {
        +int activityLogId
        +int AccountId
        +string actionType
        +string actionDetails
        +DateTime timestamp
    }
    class Restaurant {
        +int RestaurantId
        +int AccountId
        +string name
        +string cuisine
        +string address
        +string phone
        +float rating
        +boolean isOpen
    }
    class MenuItem {
        +int MenuItemId
        +int RestaurantId
        +string name
        +decimal price
        +string category
        +boolean isAvailable
    }
    class Order {
        +int OrderId
        +int AccountId
        +int RestaurantId
        +int riderAccountId
        +decimal totalAmount
        +string deliveryAddress
        +string contactPhone
        +string status
    }
    class OrderItem {
        +int OrderItemId
        +int OrderId
        +int MenuItemId
        +string itemName
        +int quantity
        +decimal price
    }
    class Payment {
        +int PaymentId
        +int OrderId
        +string paymentMethod
        +decimal amount
        +string paymentStatus
        +string transactionRef
    }
    class Delivery {
        +int DeliveryId
        +int OrderId
        +int riderAccountId
        +string deliveryStatus
        +DateTime pickupTime
        +DateTime deliveryTime
    }

    Account "1" -- "0..*" RefreshToken : owns
    Account "1" -- "0..1" Preferences : configures
    Account "1" -- "0..*" ActivityLog : generates
    Account "1" -- "0..*" Restaurant : manages
    Account "1" -- "0..*" Order : places (Customer)
    Account "1" -- "0..*" Order : assignedTo (Rider)
    Account "1" -- "0..*" Delivery : carries (Rider)
    Restaurant "1" -- "0..*" MenuItem : offers
    Restaurant "1" -- "0..*" Order : receives
    Order "1" -- "1..*" OrderItem : contains
    Order "1" -- "0..1" Payment : requires
    Order "1" -- "0..1" Delivery : tracks
    MenuItem "1" -- "0..*" OrderItem : referencedIn
    Account --> Role : hasRole
```

### Entity Relationship Diagram (ERD)
*Source:* [`docs/uml/erd_diagram.mmd`](docs/uml/erd_diagram.mmd)

```mermaid
erDiagram
    ACCOUNT ||--o{ REFRESH_TOKEN : "owns"
    ACCOUNT ||--o| PREFERENCES : "has"
    ACCOUNT ||--o{ ACTIVITY_LOG : "logs"
    ACCOUNT ||--o{ RESTAURANT : "manages"
    ACCOUNT ||--o{ ORDERS : "places"
    ACCOUNT ||--o{ ORDERS : "delivers"
    ACCOUNT ||--o{ DELIVERY : "assigned"
    RESTAURANT ||--o{ MENU_ITEM : "offers"
    RESTAURANT ||--o{ ORDERS : "receives"
    ORDERS ||--|{ ORDER_ITEM : "contains"
    MENU_ITEM ||--o{ ORDER_ITEM : "referenced by"
    ORDERS ||--o| PAYMENT : "paid via"
    ORDERS ||--o| DELIVERY : "tracked by"
```

### Sequence Diagram
*Source:* [`docs/uml/sequence_diagram.mmd`](docs/uml/sequence_diagram.mmd)

### Activity Diagram
*Source:* [`docs/uml/activity_diagram.mmd`](docs/uml/activity_diagram.mmd)

### OOP Principles & Design Patterns
- **Encapsulation:** Models encapsulate schema constraints and virtual computed properties (`Account.isVerified`, `RefreshToken.isActive`, `RefreshToken.isExpired`).
- **Abstraction & Separation of Concerns:** Layered **Controller → Service → Model** pattern hides ORM queries and business logic from HTTP routing.
- **Observer / Reactive Pattern:** Angular `BehaviorSubject` + RxJS streams (`AccountService.account`) keep navigation, profile, and role views synchronized in real time.
- **Interceptor & Guard Pattern:** `JwtInterceptor`, `ErrorInterceptor`, and `AuthGuard` centralize auth headers, error handling, and route protection.
- **Middleware Pipeline Pattern:** Express middleware (`cors`, `validateRequest`, `authorize`, `errorHandler`) processes every API request consistently.

---

## 4. Technologies Used

| Layer | Technologies & Libraries |
| :--- | :--- |
| **Frontend** | Angular 15.2, TypeScript 4.8, RxJS 7.5, Bootstrap 5.2, Bootstrap Icons 1.11 |
| **Backend** | Node.js, Express 4.21, `cors`, `cookie-parser`, `dotenv`, `rootpath` |
| **Database / ORM** | Sequelize 6.37, MySQL 8 (`mysql2`), SQLite3 auto-fallback |
| **Security & Auth** | `jsonwebtoken`, `express-jwt`, `bcryptjs`, `HttpOnly` refresh cookies |
| **Validation & Docs** | `Joi` 17.13, `swagger-ui-express`, `yamljs`, Mermaid UML |
| **Email** | `nodemailer` (with offline-safe demo error guards) |

---

## 5. Project Structure

```text
Orderonline/
├── README.md                                  # Complete Capstone Documentation
├── docs/
│   ├── PROJECT_OVERVIEW.md                    # System Overview & Context
│   └── uml/                                   # Mermaid Source Diagrams
│       ├── architecture_diagram.mmd           # System Architecture Diagram
│       ├── use_case_diagram.mmd               # Use Case Diagram
│       ├── class_diagram.mmd                  # Class Diagram (11 entities)
│       ├── erd_diagram.mmd                    # Entity Relationship Diagram
│       ├── sequence_diagram.mmd               # Order & Dispatch Sequence
│       └── activity_diagram.mmd               # Order Workflow Activity
├── orderOnlineApi/                            # Node.js / Express REST API (Port 4000)
│   ├── _helpers/                              # db.js (MySQL/SQLite), role.js, send-email.js, swagger.js
│   ├── _middleware/                           # authorize.js (403/401), validate-request.js, error-handler.js
│   ├── accounts/                              # Auth, JWT refresh, preferences, activity logs, user CRUD
│   ├── models/                                # Restaurant, MenuItem, Order, OrderItem, Payment, Delivery, Preferences, ActivityLog
│   ├── restaurants/                           # Restaurant catalog & multi-store owner APIs
│   ├── menu-items/                            # Menu CRUD with ownership checks
│   ├── orders/                                # Server-validated checkout, status sync, rider assignment
│   ├── deliveries/                            # Delivery record APIs
│   ├── payments/                              # Payment record APIs
│   ├── swagger.yaml                           # OpenAPI specification
│   └── server.js                              # Entry point (awaits db.ready before listening)
└── orderOnlineFrontend/                       # Angular 15 SPA (Port 4200)
    └── src/app/
        ├── _helpers/                          # AuthGuard, JwtInterceptor, ErrorInterceptor, appInitializer
        ├── _models/                           # TypeScript interfaces & Role enum
        ├── _services/                         # Account, Restaurant, Order, Delivery, Payment, Alert services
        ├── account/                           # Login (+ demo buttons), Register, Forgot/Reset/Verify Email
        ├── customer/                          # Search, Menu, Cart, Checkout, Live Tracker, Printable Receipt
        ├── restaurant-portal/                 # Multi-store switcher, Orders desk, Menu CRUD, Create store
        ├── rider-portal/                      # Job queue, Active deliveries, COD vs Paid labels
        ├── admin/                             # KPIs, CSV export, Audit logs, Master orders, User CRUD
        ├── profile/                           # View & update profile (synced via BehaviorSubject)
        └── home/                              # KaOnline multi-role portal switcher
```

---

## 6. Installation & Setup Instructions

### Prerequisites
- **Node.js** `v18+` (tested on `v24.21.0`) and **npm**
- *(Optional)* **MySQL 8** running on `localhost:3306` — if offline, the API automatically creates and uses `orderonline.sqlite` with zero extra setup.

### Step 1: Start the Backend API (`orderOnlineApi`)
```bash
cd orderOnlineApi
npm install
npm start
```
- API URL: `http://localhost:4000`
- Swagger API Docs: `http://localhost:4000/api-docs`
- Demo accounts, 3 restaurants, 6 menu items, and a sample order are seeded automatically on first launch.

### Step 2: Start the Frontend (`orderOnlineFrontend`)
Open a second terminal:
```bash
cd orderOnlineFrontend
npm install
npm start
```
- App URL: `http://localhost:4200`
- To run a production build check: `npx ng build`

---

## 7. Demo Accounts & API Endpoints

All pre-seeded demo accounts share the password: **`Password123!`**

| Role | Email | Password | Capabilities |
| :--- | :--- | :--- | :--- |
| **Admin** | `admin@kaonline.com` | `Password123!` | KPIs, CSV report, audit logs, user CRUD, rider override |
| **Restaurant** | `restaurant@kaonline.com` | `Password123!` | Manages all 3 demo stores, menus, and kitchen orders |
| **Rider** | `rider@kaonline.com` | `Password123!` | Available job queue, accept & complete deliveries |
| **Customer** | `customer@kaonline.com` | `Password123!` | Browse/search, cart, checkout, tracking, printable receipt |

### Main API Route Groups
- `/accounts` — `POST /authenticate`, `/register`, `/refresh-token`, `/revoke-token`, `/forgot-password`, `/reset-password`, `GET/PUT /:AccountId/preferences`, `GET /:AccountId/activity`, `GET /activity-logs`, CRUD `/`
- `/restaurants` — `GET /`, `GET /my-restaurant`, `GET /my-restaurants`, `GET /:id`, `POST /`, `PUT /:id`, `DELETE /:id`
- `/menu-items` — `GET /restaurant/:restaurantId`, `GET /:id`, `POST /`, `PUT /:id`, `DELETE /:id`
- `/orders` — `GET /` *(Admin)*, `GET /my-orders`, `GET /restaurant/:restaurantId`, `GET /rider-deliveries`, `GET /available-for-rider`, `POST /`, `PUT /:id/status`, `PUT /:id/assign-rider`, `DELETE /:id`
- `/deliveries` — `GET /`, `GET /order/:orderId`, `PUT /:id`
- `/payments` — `GET /`, `GET /order/:orderId`, `PUT /:id/status`

---

## 8. Challenges, Fixes & Lessons Learned

| Challenge Found | Fix Applied | Lesson Learned |
| :--- | :--- | :--- |
| `401` returned on role mismatch caused `ErrorInterceptor` to log users out during portal switching | Returned proper **`403 Forbidden`** for insufficient role permissions and only auto-logout on `401` | Use accurate HTTP status codes (`401` vs `403`) to separate auth from authorization |
| Joi `registerSchema` stripped `role` field and offline SMTP caused 500 errors | Added `role` to Joi schemas and wrapped SMTP calls in `try/catch` | Always test validation schemas and external dependencies in offline demo environments |
| Claimed orders stayed in Rider Available Queue & customers couldn't see assigned rider | Filtered `riderAccountId: null` and added `Rider` include to `getByCustomer()` | Sync backend query filters and ORM includes with every UI state |
| Client could tamper with `totalAmount` or order sold-out / closed-store items | Computed authoritative total from DB `MenuItem` prices and checked `isOpen`/`isAvailable` | Never trust client-submitted prices or stock status on the backend |
| `Preferences` & `ActivityLog` routes used `req.params.id` (`undefined`) and non-existent `userId` column | Fixed route params, fixed column name to `AccountId`, removed hiding `defaultScope` | Verify route parameter names and ORM column names with end-to-end tests |
| Server could accept requests before Sequelize finished syncing | Exported `db.ready` and awaited it before `app.listen()`, with `sync()` fallback | Prevent async startup race conditions explicitly |

---

## 9. Conclusion & Future Improvements

**KaOnline** delivers a working, full-stack, multi-role food delivery platform with clean Object-Oriented architecture, secure authentication, resilient database setup, real reporting outputs, and complete UML/README documentation.

### Potential Future Improvements
1. **Real-Time Push Updates** — WebSockets / Server-Sent Events (SSE) for instant kitchen and rider alerts without manual refresh.
2. **Live GPS Map Tracking** — Interactive map showing simulated rider movement from pickup to drop-off.
3. **Live Payment Gateway Integration** — Real GCash / Stripe webhooks with verified payment callbacks.
4. **Ratings & Reviews** — Customer feedback and automatic restaurant rating recalculation.
