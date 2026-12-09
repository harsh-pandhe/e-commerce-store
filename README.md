<div align="center">

# E-Commerce Store — Full-Stack MERN Storefront & Admin Suite

**Production-grade online retail platform with dual Shopping & Admin portals, Cloudinary media pipeline, and PayPal checkout.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Security Policy](https://img.shields.io/badge/Security-Policy-green.svg)](SECURITY.md)
[![Private Core](https://img.shields.io/badge/Source-Private%20Core-orange.svg)](.github/ISSUE_TEMPLATE/request_access.yml)

Architecture & Showcase Repository

</div>

---

## Overview

This public repository serves as the **documentation, architecture showcase, changelog, and issue tracker** for **e-commerce-store**. To protect operational configurations, API keys, and proprietary core logic, the source code is maintained in the private companion repository `harsh-pandhe/e-commerce-store-core`.

## Key Capabilities

- **Customer Storefront:** Faceted catalog filtering, live search, product detail modals, verified star ratings & reviews
- **Cart & Checkout:** Persistent MongoDB cart, multi-address book, PayPal checkout & order tracking
- **Admin Command Center:** Inventory CRUD, Cloudinary image upload, order lifecycle & status management
- **Security & Auth:** JWT cookie sessions, bcryptjs password hashing, environment-isolated secrets

## System Architecture

```mermaid
flowchart TD
    U[Shopper / Admin Browser] --> FE[React + Vite + Radix UI]
    FE -->|REST + Cookies| API[Express API Server]
    API --> AUTH[JWT + bcryptjs Auth]
    API --> DB[(MongoDB Atlas)]
    API --> CLD[Cloudinary Media CDN]
    API --> PP[PayPal Checkout SDK]
```

## Request / Data Flow

```mermaid
sequenceDiagram
    actor User
    participant Client as React Storefront
    participant API as Express Server
    participant DB as MongoDB
    participant PayPal as PayPal SDK
    User->>Client: Add to Cart & Checkout
    Client->>API: POST /api/shop/order/create
    API->>PayPal: Create Payment Intent
    PayPal-->>Client: Approval URL
    User->>PayPal: Authorize Payment
    API->>DB: Capture & Persist Order
```

## Technology Stack

| Layer | Technology |
|---|---|
| **Frontend** | React 18 + Vite + Tailwind CSS + Radix UI |
| **Backend** | Node.js + Express + REST API |
| **Database** | MongoDB + Mongoose |
| **Auth** | JWT + HttpOnly Cookies + bcryptjs |
| **Media & Pay** | Cloudinary SDK + PayPal REST SDK |

## Dual-Repo Security Model

```mermaid
flowchart LR
    PUB[Public Showcase: e-commerce-store] -->|Docs, Issues, Releases| EXT[Community / Recruiters]
    EXT -->|Access Request Issue| REV[Maintainer Review]
    REV -->|Approved| CORE[Private Core: e-commerce-store-core]
```

## Request Private Core Access

Recruiters, collaborators, and technical reviewers can request read access to `e-commerce-store-core`:
1. Open an issue using the **[Request Private Core Access](.github/ISSUE_TEMPLATE/request_access.yml)** template, or
2. Reach out directly via the contact channels below.

## Contact

- **Author:** Harsh Pandhe
- **Portfolio:** https://harshpandhe.com
- **GitHub:** [@harsh-pandhe](https://github.com/harsh-pandhe)
- **Email:** harshpandhehome@gmail.com
