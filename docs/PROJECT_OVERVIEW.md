# Project Overview & System Architecture Document

## Project Title
**KaOnline - Multi-Role Food & Online Shopping Order Delivery System**

---

## 1. Problem Statement & Context
In urban and semi-urban communities, local food vendors, small restaurant merchants, and independent delivery couriers face fragmented digital tools:
- **For Customers:** Navigating multiple platforms with inconsistent interfaces, unreliable tracking, and complex payment methods causes frustration.
- **For Restaurant Owners & Merchants:** Existing marketplace platforms charge high commissions and offer rigid order control, making menu and inventory adjustments cumbersome.
- **For Delivery Couriers / Riders:** Couriers lack direct, transparent access to available local order dispatch pools and streamlined navigation instructions.
- **For System Administrators:** Managing multi-tenant roles, user permissions, audit logs, and account security across disparate systems leads to operational bottlenecks.

**KaOnline** solves these issues by providing a unified, full-stack, multi-role web application built with object-oriented design (OOD) principles. It connects Customers, Restaurant Owners, Delivery Riders, and Administrators in a single seamless digital ecosystem.

---

## 2. Target Users & Stakeholders

| Stakeholder Role | Description & Primary Responsibilities |
| :--- | :--- |
| **👤 Customer** | End-users browsing food/store catalogs, managing shopping carts, placing orders, executing payments, and tracking real-time delivery status. |
| **👨‍🍳 Restaurant Owner / Merchant** | Business managers creating and managing restaurant profiles, configuring menu catalog items/pricing, receiving live order alerts, and updating order status (`Pending` -> `Preparing`). |
| **🛵 Delivery Rider** | Logistics couriers accepting available delivery jobs, navigating pickup and dropoff destinations, updating delivery progress (`In Transit` -> `Delivered`). |
| **🛡️ System Administrator** | Platform admins managing system accounts, revoking access tokens, auditing platform transactions, and overseeing system health. |

---

## 3. System Objectives
1. **Seamless Multi-Actor Workspace:** Provide specialized interfaces for Customers, Restaurants, Riders, and Admins while maintaining a single backend domain logic.
2. **Object-Oriented Architecture:** Implement strict encapsulation, inheritance, polymorphism, and modular domain models using Node.js/Sequelize ORM and Angular 15 services.
3. **End-to-End Order & Delivery Fulfillment:** Enable automated order creation, item subtotal calculation, payment gateway simulation (GCash / Card / COD), and rider dispatch workflows.
4. **Robust Authentication & Security:** Implement JWT access tokens, refresh token rotators, role-based authorization guards, and password hashing via `bcryptjs`.
5. **Interactive UI / UX:** Deliver a high-performance, mobile-responsive Angular web application featuring active role-view switching and real-time UI state updates.

---

## 4. Major System Modules
- **Authentication & Account Module:** Handles user registration, email verification, JWT issuance, token refresh, password resets, and role control (`Admin`, `Restaurant`, `Rider`, `Customer`).
- **Merchant & Menu Management Module:** Enables restaurant owners to customize store branding, cuisine categories, price list, and stock availability toggles (`isAvailable`).
- **Customer Marketplace & Cart Module:** Provides dynamic restaurant discovery, food search, interactive shopping cart management, delivery address input, and checkout execution.
- **Payment Processing Module:** Supports multiple payment channels (`GCash / E-Wallet`, `Credit Card`, `Cash on Delivery`), tracks payment state, and stores transaction reference codes.
- **Rider Dispatch & Tracking Module:** Queues orders for courier pickup, calculates estimated delivery time, tracks delivery stages (`Assigned`, `In Transit`, `Delivered`), and logs timestamps.
- **Admin Management Module:** Admin portal for user user management, permission elevation, refresh token revocation, and system metrics inspection.
