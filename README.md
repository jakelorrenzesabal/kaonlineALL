# KaOnline - Multi-Role Food & Online Shopping Order Delivery System

[![Node.js](https://img.shields.io/badge/Node.js-18.x%20%7C%2020.x-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![Angular](https://img.shields.io/badge/Angular-15.x-DD0031?logo=angular&logoColor=white)](https://angular.io/)
[![Express](https://img.shields.io/badge/Express-4.21-000000?logo=express&logoColor=white)](https://expressjs.com/)
[![Sequelize](https://img.shields.io/badge/Sequelize-ORM%20(MySQL%20%2F%20SQLite)-52B0E7?logo=sequelize&logoColor=white)](https://sequelize.org/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

---

## Table of Contents
- [1. Project Title](#1-project-title)
- [2. Project Description](#2-project-description)
  - [Problem Being Addressed](#problem-being-addressed)
  - [Target Users & Stakeholders](#target-users--stakeholders)
  - [System Objectives](#system-objectives)
  - [Major Features & Modules](#major-features--modules)
- [3. Objectives](#3-objectives)
- [4. Key Features](#4-key-features)
- [5. Technology Stack](#5-technology-stack)
- [6. Project Structure](#6-project-structure)
- [7. Setup & Execution Instructions](#7-setup--execution-instructions)
  - [Prerequisites](#prerequisites)
  - [Backend Setup (`orderOnlineApi`)](#backend-setup-orderonlineapi)
  - [Frontend Setup (`orderOnlineFrontend`)](#frontend-setup-orderonlinefrontend)
  - [Default Pre-seeded Demo Credentials](#default-pre-seeded-demo-credentials)
- [8. UML Diagrams](#8-uml-diagrams)
  - [8.1 Use Case Diagram](#81-use-case-diagram)
  - [8.2 Class Diagram](#82-class-diagram)
  - [8.3 Sequence Diagram](#83-sequence-diagram)
  - [8.4 Activity Diagram](#84-activity-diagram)
- [9. Repository & Documentation Links](#9-repository--documentation-links)

---

## 1. Project Title
**KaOnline: An Enterprise Multi-Role Online Food & Shopping Order Delivery Platform**

---

## 2. Project Description

### Problem Being Addressed
Traditional online shopping and local food ordering setups often operate in fragmented silos. Small-to-medium restaurant businesses, independent food vendors, and freelance delivery couriers frequently lack access to an affordable, unified platform that synchronizes the ordering lifecycle from end to end. 

Customers endure clunky interfaces with disconnected order tracking; merchants face steep barrier-to-entry commissions and inflexible menu controls; and couriers face inconsistent dispatching mechanisms. Furthermore, academic and enterprise software demonstrations require clear, role-segregated workflows (Customer, Merchant, Rider, and Administrator) that adhere strictly to object-oriented programming (OOP) principles and clean software architecture.

### Target Users & Stakeholders
1. **Customers (Buyers):** Individuals seeking to explore local restaurant catalogs, customize orders, execute electronic or COD payments, and monitor order deliveries in real time.
2. **Restaurant Owners (Merchants):** Food vendors and kitchen staff who curate restaurant details, manage menu items (pricing, availability, categorization), and fulfill incoming customer orders.
3. **Delivery Riders (Couriers):** Independent logistics agents who claim dispatched orders, navigate pickup and delivery locations, and update transit statuses.
4. **Platform Administrators:** System overseers who monitor platform transactions, manage user accounts, assign role permissions, and maintain data integrity.

### System Objectives
- Bridge the communication gap between buyers, food vendors, and delivery couriers through an automated web platform.
- Enforce strict Object-Oriented Design (OOD) standards, including abstraction, encapsulation, inheritance, and modularity across the API backend and Angular client.
- Provide a resilient, persistent data layer powered by Sequelize ORM supporting both MySQL and an automatic zero-config SQLite fallback.
- Deliver an interactive, responsive user experience complete with multi-role portal switching for live demonstration and academic evaluation.

### Major Features & Modules
- **Authentication & Security Module:** JWT-based stateless authentication, refresh token rotation, email verification routines, and bcrypt password hashing.
- **Customer Food Marketplace & Cart Module:** Dynamic restaurant catalog browsing, real-time item search, customizable cart management, and seamless order checkout.
- **Merchant Management Portal:** Live order processing desk, menu item catalog editor (availability toggles, image links, categories), and restaurant profile configuration.
- **Courier / Rider Dispatch Desk:** Available order queue, one-click delivery assignment, live order progress updates (`Assigned` -> `In Transit` -> `Delivered`).
- **Payment & Settlement Handler:** Multi-option checkout supporting GCash / E-Wallet, Credit Card, and Cash on Delivery (COD) with automated receipt references.
- **Admin Management Console:** Centralized user management, role elevation, token revocation, and system monitoring.

---

## 3. Objectives
- **Architectural Excellence:** Implement a decoupled, service-oriented architecture (SOA) adhering to SOLID principles and OOP design patterns.
- **Role-Based Access Control (RBAC):** Provide granular authorization guards preventing unauthorized data access across Customer, Restaurant, Rider, and Admin endpoints.
- **Dual-Database Resilience:** Eliminate local environment setup barriers by auto-detecting MySQL connectivity and falling back to a self-contained SQLite database with pre-seeded demo records.
- **Auditability & Traceability:** Ensure each order lifecycle event is recorded with relational integrity across Accounts, Orders, OrderItems, Payments, and Deliveries.

---

## 4. Key Features

### 👤 Customer Features
- **Account Self-Service:** Register with email verification, log in, manage profile information, and request password resets.
- **Store & Cuisine Discovery:** Browse partner restaurants, filter by culinary category, view average ratings, and inspect opening hours.
- **Menu Customization & Cart:** Select food items, adjust quantities, review itemized price breakdowns, and enter special cooking/delivery instructions.
- **Flexible Checkout & Payment:** Choose between GCash / E-Wallet, Credit Card, or Cash on Delivery (COD) with immediate order status tracking.
- **Order History & Tracking:** View live status transitions (`Pending` ➔ `Preparing` ➔ `Out for Delivery` ➔ `Delivered`).

### 👨‍🍳 Restaurant Owner Features
- **Storefront Profile Control:** Update restaurant name, cuisine specialty, address, contact phone, and operating status (Open / Closed).
- **Menu Item Management:** Add new dishes, adjust prices, edit descriptions, upload/link food images, and toggle immediate item availability (`isAvailable`).
- **Live Kitchen Order Desk:** View orders placed by customers in real time and transition state to `Preparing` or `Cancelled`.

### 🛵 Delivery Rider Features
- **Available Job Pool:** View open orders awaiting dispatch across local restaurants.
- **Order Claiming & Assignment:** Accept orders, view customer drop-off addresses, contact numbers, and delivery instructions.
- **Delivery Lifecycle Updates:** Update dispatch state to `In Transit` upon pickup and mark `Delivered` upon customer handover.

### 🛡️ Administrator Features
- **User & Account Management:** Full CRUD operations on user accounts, change user roles, and manually verify accounts.
- **Security Oversight:** Revoke active refresh tokens, investigate suspicious sessions, and audit system records.
- **Multi-Role Portal Switcher:** Convenient top navigation banner enabling instant perspective switching during live reviews and testing.

---

## 5. Technology Stack

### Frontend Architecture
- **Framework:** [Angular 15](https://angular.io/) (TypeScript)
- **UI & Styling:** [Bootstrap 5](https://getbootstrap.com/), Bootstrap Icons, Vanilla CSS Design System
- **State & Reactive Programming:** RxJS Observables, BehaviorSubjects for real-time authentication & session streaming
- **HTTP & Routing:** Angular Router with custom `AuthGuard` route protection and HTTP Interceptors for JWT token attachment

### Backend Architecture
- **Runtime:** [Node.js](https://nodejs.org/) (v18+ / v20+)
- **Web Framework:** [Express 4](https://expressjs.com/) (RESTful API architecture)
- **Object-Relational Mapping (ORM):** [Sequelize 6](https://sequelize.org/)
- **Databases:** MySQL 8+ (primary production dialect) with zero-config SQLite3 fallback for local development
- **Security & Authentication:** `jsonwebtoken` (JWT), `express-jwt`, `bcryptjs` password hashing, `cookie-parser`
- **Validation & Documentation:** `Joi` schema validation, `Swagger UI` (`swagger-ui-express`, `yamljs`)
- **Email Service:** `nodemailer` email transport

### Object-Oriented Design (OOP) Principles Applied
1. **Encapsulation:** Domain models encapsulate entity state and enforce integrity rules (e.g., `OrderItem.getSubtotal()`, `Account.verifyPassword()`).
2. **Abstraction:** Service layers (`order.service.js`, `account.service.js`) abstract complex ORM queries and business validation from API route controllers.
3. **Inheritance & Hierarchy:** Standardized response handlers, middleware authorization contracts, and model associations (`hasMany`, `belongsTo`, `hasOne`).
4. **Polymorphism:** Unified order status handlers and role-based portal switching logic responding dynamically based on current user actor types.

---

## 6. Project Structure

```text
Orderonline/
├── README.md                                # Root Project Documentation & UML Specification
├── docs/                                    # Documentation Directory
│   ├── PROJECT_OVERVIEW.md                  # Comprehensive Project Overview & Architecture Guide
│   └── uml/                                 # UML Diagram Source Artifacts
│       ├── use_case_diagram.mmd             # Use Case Diagram (Mermaid Specification)
│       ├── class_diagram.mmd                # Class Diagram (Mermaid Specification)
│       ├── sequence_diagram.mmd             # Sequence Diagram (Mermaid Specification)
│       └── activity_diagram.mmd             # Activity Diagram (Mermaid Specification)
│
├── orderOnlineApi/                          # Backend RESTful API (Node.js / Express / Sequelize)
│   ├── _helpers/                            # Utility helpers (db.js ORM, role.js, send-email.js)
│   ├── _middleware/                         # Express middleware (authorize.js, error-handler.js)
│   ├── accounts/                            # Account domain (controller, service, model)
│   ├── models/                              # Domain models (Restaurant, MenuItem, Order, etc.)
│   ├── restaurants/                         # Restaurant catalog controller & service
│   ├── menu-items/                          # Menu item controller & service
│   ├── orders/                              # Order processing controller & service
│   ├── deliveries/                          # Delivery logistics controller & service
│   ├── payments/                            # Payment transaction controller & service
│   ├── config.json                          # Database and JWT secret configuration
│   ├── swagger.yaml                         # OpenAPI / Swagger 3.0 API specifications
│   ├── server.js                            # Application bootstrap and server entry point
│   └── package.json                         # Node dependencies & npm scripts
│
└── orderOnlineFrontend/                     # Frontend Single Page Application (Angular 15)
    ├── src/
    │   ├── app/
    │   │   ├── _components/                 # Reusable UI components (Alerts, Navbar)
    │   │   ├── _helpers/                    # Auth guards, JWT interceptors, error interceptors
    │   │   ├── _models/                     # TypeScript domain models & interfaces
    │   │   ├── _services/                   # Angular HTTP data services (Account, Order, etc.)
    │   │   ├── account/                     # Authentication views (Login, Register, Forgot Password)
    │   │   ├── admin/                       # Administrator management dashboard
    │   │   ├── customer/                    # Customer marketplace, food catalog, cart & checkout
    │   │   ├── restaurant-portal/           # Merchant kitchen order desk & menu editor
    │   │   ├── rider-portal/                # Courier dispatch & delivery progress desk
    │   │   ├── home/                        # Landing view & dynamic role portal switcher
    │   │   ├── profile/                     # User profile settings & detail view
    │   │   ├── app-routing.module.ts        # Client-side route configuration
    │   │   └── app.module.ts                # Main Angular module declarations
    │   ├── index.html                       # Base HTML entry point
    │   └── styles.css                       # Global design styles
    ├── angular.json                         # Angular CLI build workspace configuration
    └── package.json                         # Client-side npm dependencies
```

---

## 7. Setup & Execution Instructions

### Prerequisites
Make sure you have the following installed on your machine:
- **Node.js**: `v18.x` or `v20.x` ([Download Node.js](https://nodejs.org/))
- **npm**: `v9.x` or newer (bundled with Node.js)
- *(Optional)* **MySQL Server**: If MySQL is not running on port `3306`, the system will automatically initialize a local `orderonline.sqlite` database file with zero manual configuration.

---

### Backend Setup (`orderOnlineApi`)

1. Open a terminal and navigate to the API directory:
   ```bash
   cd orderOnlineApi
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the API server:
   ```bash
   npm start
   ```
   *Alternative for development with auto-reload:*
   ```bash
   npm run dev
   ```

4. Verify backend status:
   - API Server runs at: `http://localhost:4000`
   - Interactive Swagger API Documentation: `http://localhost:4000/api-docs`
   - Note: On first run, demo accounts, restaurants, menus, and sample orders are automatically seeded into the database!

---

### Frontend Setup (`orderOnlineFrontend`)

1. Open a second terminal window and navigate to the frontend directory:
   ```bash
   cd orderOnlineFrontend
   ```

2. Install client dependencies:
   ```bash
   npm install
   ```

3. Launch the Angular development server:
   ```bash
   npm start
   ```
   *or using the Angular CLI:*
   ```bash
   npx ng serve --open
   ```

4. Open your web browser and navigate to:
   ```text
   http://localhost:4200
   ```

---

### Default Pre-seeded Demo Credentials

All test accounts share the common default password: **`Password123!`**

| Role / Perspective | Email Address | Password | Intended Role Capabilities |
| :--- | :--- | :--- | :--- |
| **🛡️ Administrator** | `admin@kaonline.com` | `Password123!` | System settings, user accounts, and portal switching |
| **👨‍🍳 Restaurant Owner** | `restaurant@kaonline.com` | `Password123!` | Restaurant catalog, menu items, kitchen orders desk |
| **🛵 Delivery Rider** | `rider@kaonline.com` | `Password123!` | Delivery job board, order pickup, drop-off confirmation |
| **👤 Customer** | `customer@kaonline.com` | `Password123!` | Store browsing, food ordering, cart, live order tracking |

> **Pro-Tip:** The top header of the application includes an interactive **KaOnline Portal Switcher**, allowing instant exploration of the system from Customer, Restaurant, Rider, or Admin perspectives!

---

## 8. UML Diagrams

The proposed design models the system using four core UML diagrams. The diagrams are presented below using standard Mermaid format and are also stored in the [`docs/uml/`](docs/uml/) directory.

---

### 8.1 Use Case Diagram
*Source File:* [docs/uml/use_case_diagram.mmd](docs/uml/use_case_diagram.mmd)

This diagram details all four major actors (**Customer**, **Restaurant Owner**, **Delivery Rider**, and **System Admin**) along with system boundaries and functional use cases.

```mermaid
graph TD
    %% Actors
    Customer(("👤 Customer"))
    RestaurantOwner(("👨‍🍳 Restaurant Owner"))
    Rider(("🛵 Delivery Rider"))
    Admin(("🛡️ System Admin"))

    subgraph KaOnline ["KaOnline Food & Order Delivery System Boundary"]
        %% Account Management
        UC_Auth["UC-1: Register & Authenticate Account"]
        UC_Profile["UC-2: Manage User Profile & Tokens"]
        
        %% Customer Use Cases
        UC_BrowseRes["UC-3: Browse Restaurants & Categories"]
        UC_SearchMenu["UC-4: Search & Filter Menu Items"]
        UC_ManageCart["UC-5: Manage Shopping Cart"]
        UC_Checkout["UC-6: Place Order & Checkout"]
        UC_Payment["UC-7: Process Payment (GCash/Card/COD)"]
        UC_TrackOrder["UC-8: Track Live Order & Delivery Status"]
        
        %% Restaurant Use Cases
        UC_ManageRestProfile["UC-9: Manage Restaurant Profile"]
        UC_ManageMenu["UC-10: Manage Menu Catalog & Availability"]
        UC_ManageOrders["UC-11: Process Incoming Orders & Update Status"]
        
        %% Rider Use Cases
        UC_ViewDeliveries["UC-12: View Available Delivery Requests"]
        UC_AcceptDelivery["UC-13: Accept & Assign Order Delivery"]
        UC_UpdateDeliveryStatus["UC-14: Update Transit & Delivery Progress"]
        
        %% Admin Use Cases
        UC_AdminUsers["UC-15: Manage Accounts & Role Permissions"]
        UC_AdminSystem["UC-16: Monitor System Orders & Platform Metrics"]
    end

    %% Customer Links
    Customer --> UC_Auth
    Customer --> UC_Profile
    Customer --> UC_BrowseRes
    Customer --> UC_SearchMenu
    Customer --> UC_ManageCart
    Customer --> UC_Checkout
    Customer --> UC_Payment
    Customer --> UC_TrackOrder

    %% Restaurant Owner Links
    RestaurantOwner --> UC_Auth
    RestaurantOwner --> UC_Profile
    RestaurantOwner --> UC_ManageRestProfile
    RestaurantOwner --> UC_ManageMenu
    RestaurantOwner --> UC_ManageOrders

    %% Rider Links
    Rider --> UC_Auth
    Rider --> UC_Profile
    Rider --> UC_ViewDeliveries
    Rider --> UC_AcceptDelivery
    Rider --> UC_UpdateDeliveryStatus

    %% Admin Links
    Admin --> UC_Auth
    Admin --> UC_Profile
    Admin --> UC_AdminUsers
    Admin --> UC_AdminSystem
    Admin --> UC_ManageOrders
    Admin --> UC_UpdateDeliveryStatus

    %% Dependencies / Includes / Extends
    UC_Checkout ..> UC_Payment : <<include>>
    UC_Checkout ..> UC_TrackOrder : <<trigger>>
    UC_ManageOrders ..> UC_ViewDeliveries : <<notify>>
```

---

### 8.2 Class Diagram
*Source File:* [docs/uml/class_diagram.mmd](docs/uml/class_diagram.mmd)

This diagram highlights the Object-Oriented design of the domain model, capturing class attributes, visibility, methods, multiplicities, and relationships.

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
        +boolean acceptTerms
        +DateTime verified
        +DateTime created
        +DateTime updated
        +verifyPassword(password: string) boolean
        +isVerified() boolean
    }

    class RefreshToken {
        +int id
        +int AccountId
        +string token
        +DateTime expires
        +DateTime created
        +string createdByIp
        +DateTime revoked
        +string revokedByIp
        +string replacedByToken
        +isExpired() boolean
        +isActive() boolean
    }

    class Restaurant {
        +int RestaurantId
        +int AccountId
        +string name
        +string cuisine
        +string description
        +string address
        +string phone
        +float rating
        +string imageUrl
        +boolean isOpen
        +toggleOpenStatus() boolean
        +updateDetails(data: Object) void
    }

    class MenuItem {
        +int MenuItemId
        +int RestaurantId
        +string name
        +string description
        +decimal price
        +string category
        +string imageUrl
        +boolean isAvailable
        +toggleAvailability() boolean
        +setPrice(newPrice: decimal) void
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
        +string specialInstructions
        +DateTime created
        +updateStatus(newStatus: string) void
        +assignRider(riderId: int) void
    }

    class OrderItem {
        +int OrderItemId
        +int OrderId
        +int MenuItemId
        +string itemName
        +int quantity
        +decimal price
        +getSubtotal() decimal
    }

    class Payment {
        +int PaymentId
        +int OrderId
        +string paymentMethod
        +decimal amount
        +string paymentStatus
        +string transactionRef
        +processPayment() boolean
    }

    class Delivery {
        +int DeliveryId
        +int OrderId
        +int riderAccountId
        +string deliveryStatus
        +DateTime pickupTime
        +int estimatedMinutes
        +string deliveryNotes
        +updateStatus(status: string) void
    }

    %% Relationships & Multiplicities
    Account "1" -- "0..*" RefreshToken : owns
    Account "1" -- "0..*" Restaurant : manages
    Account "1" -- "0..*" Order : places (as Customer)
    Account "1" -- "0..*" Order : assignedTo (as Rider)
    Account "1" -- "0..*" Delivery : carries (as Rider)

    Restaurant "1" -- "0..*" MenuItem : offers
    Restaurant "1" -- "0..*" Order : receives

    Order "1" -- "1..*" OrderItem : contains
    Order "1" -- "0..1" Payment : requires
    Order "1" -- "0..1" Delivery : tracks
    MenuItem "1" -- "0..*" OrderItem : referencedIn
    Account --> Role : hasRole
```

---

### 8.3 Sequence Diagram
*Source File:* [docs/uml/sequence_diagram.mmd](docs/uml/sequence_diagram.mmd)

This sequence diagram illustrates the complete interactive message exchange across system participants for order creation, restaurant preparation, and rider delivery assignment.

```mermaid
sequenceDiagram
    autonumber
    actor Customer as 👤 Customer
    participant UI as 🖥️ Angular Frontend
    participant API as ⚙️ Express Order Controller
    participant DB as 🗄️ Database (Sequelize)
    actor Rest as 👨‍🍳 Restaurant Owner
    actor Rider as 🛵 Delivery Rider

    %% Order Creation & Payment
    Customer->>UI: Select items & click "Place Order"
    UI->>API: POST /orders (RestaurantId, items, deliveryAddress, paymentMethod)
    API->>DB: Create Order (Status: 'Pending')
    API->>DB: Bulk Create OrderItems
    API->>DB: Create Payment Record (Status: 'Completed' / 'Pending')
    DB-->>API: Saved Order Entity
    API-->>UI: Return Order Details & Confirmation
    UI-->>Customer: Display Order Confirmation & Live Tracking

    %% Restaurant Order Preparation
    Rest->>UI: View Incoming Orders
    UI->>API: GET /orders/restaurant/:restaurantId
    API->>DB: Fetch Active Restaurant Orders
    DB-->>API: Return Order List
    API-->>UI: Display Pending Orders
    Rest->>UI: Click "Start Preparing"
    UI->>API: PUT /orders/:id/status (status: 'Preparing')
    API->>DB: Update Order Status to 'Preparing'
    DB-->>API: Updated Order
    API-->>UI: Status Updated Notification

    %% Delivery Rider Dispatch
    Rider->>UI: View Available Deliveries
    UI->>API: GET /orders/available-for-rider
    API->>DB: Fetch Orders ('Preparing' / 'Pending')
    DB-->>API: Order List
    API-->>UI: Display Jobs
    Rider->>UI: Click "Accept Delivery Job"
    UI->>API: PUT /orders/:id/assign-rider (riderAccountId)
    API->>DB: Update Order (riderAccountId & Status: 'Out for Delivery')
    API->>DB: Create / Update Delivery (Status: 'In Transit')
    DB-->>API: Delivery Assigned
    API-->>UI: Confirmation

    %% Fulfillment
    Rider->>UI: Click "Mark Delivered"
    UI->>API: PUT /orders/:id/status (status: 'Delivered')
    API->>DB: Update Order & Delivery status to 'Delivered'
    DB-->>API: Order Complete
    API-->>UI: Success Notification
    UI-->>Customer: Real-time UI Update: Order Delivered!
```

---

### 8.4 Activity Diagram
*Source File:* [docs/uml/activity_diagram.mmd](docs/uml/activity_diagram.mmd)

This activity diagram outlines the end-to-end workflow, branches, decision points, and alternate execution paths from customer checkout to rider fulfillment.

```mermaid
stateDiagram-v2
    [*] --> BrowseCatalog : Customer logs into system

    state "Customer Order Placement Workflow" as CustomerWorkflow {
        BrowseCatalog --> ViewMenu : Select Restaurant
        ViewMenu --> AddToCart : Choose Menu Items & Quantities
        AddToCart --> ReviewCart : View Cart Summary
        ReviewCart --> CheckoutForm : Click Checkout
        CheckoutForm --> SelectPayment : Enter Delivery Address & Phone
        SelectPayment --> SubmitOrder : Select Payment (GCash / Card / COD)
    }

    SubmitOrder --> VerifyPayment

    state PaymentDecision <<choice>>
    VerifyPayment --> PaymentDecision
    PaymentDecision --> PaymentFailed : Payment Declined
    PaymentFailed --> SelectPayment : Retry Payment
    PaymentDecision --> OrderCreated : Payment Approved / COD Selected

    OrderCreated --> RestaurantNotification

    state "Restaurant Processing Workflow" as RestWorkflow {
        RestaurantNotification --> ReviewOrder : Restaurant receives alert
        state AcceptDecision <<choice>>
        ReviewOrder --> AcceptDecision
        AcceptDecision --> CancelOrder : Reject Order / Out of Stock
        AcceptDecision --> PrepareFood : Accept Order & Begin Preparation
        PrepareFood --> PackOrder : Food Ready for Dispatch
    }

    CancelOrder --> RefundCustomer : Notify Customer & Refund
    RefundCustomer --> [*]

    PackOrder --> RiderDispatch

    state "Rider Delivery Workflow" as RiderWorkflow {
        RiderDispatch --> AvailablePool : Order marked ready for pickup
        AvailablePool --> AcceptJob : Rider accepts delivery assignment
        AcceptJob --> PickupOrder : Rider picks up food from restaurant
        PickupOrder --> InTransit : Rider travels to delivery address
        InTransit --> HandoverFood : Rider arrives & contacts customer
    }

    HandoverFood --> CustomerReceives

    state CustomerReceivesDecision <<choice>>
    CustomerReceives --> CustomerReceivesDecision
    CustomerReceivesDecision --> MarkDelivered : Successful Delivery
    MarkDelivered --> [*] : Order Completed
```

---

## 9. Repository & Documentation Links

- **Detailed Project Overview:** [docs/PROJECT_OVERVIEW.md](docs/PROJECT_OVERVIEW.md)
- **Use Case Diagram Source:** [docs/uml/use_case_diagram.mmd](docs/uml/use_case_diagram.mmd)
- **Class Diagram Source:** [docs/uml/class_diagram.mmd](docs/uml/class_diagram.mmd)
- **Sequence Diagram Source:** [docs/uml/sequence_diagram.mmd](docs/uml/sequence_diagram.mmd)
- **Activity Diagram Source:** [docs/uml/activity_diagram.mmd](docs/uml/activity_diagram.mmd)
- **Interactive Swagger API Docs:** Available when API is running at `http://localhost:4000/api-docs`
