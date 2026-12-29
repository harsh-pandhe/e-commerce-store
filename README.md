<div align="center">

# E-Commerce Store (shelved)

**A full-stack MERN online shop with a customer storefront and an admin panel, Cloudinary image uploads and PayPal checkout.**

[![Status: Shelved](https://img.shields.io/badge/status-shelved%20Dec%202026-lightgrey.svg)](#status)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

</div>

> **Status: shelved in December 2026.** It is not in use, the Vercel deployment is paused, and this repository is archived (read-only). It stays here as a record of the project.

## What it was

A learning-and-portfolio build of a complete online shop:

- **Storefront:** product listing with filters and sorting, live search, product details, star ratings and reviews.
- **Cart and checkout:** cart saved per user, saved addresses, PayPal checkout (sandbox), order history.
- **Admin panel:** add, edit and delete products with Cloudinary image upload, feature banners, order list and status updates.
- **Accounts:** register and sign in with JWT in an HttpOnly cookie and bcrypt-hashed passwords; admin and shopper roles.

## How it worked

```mermaid
flowchart TD
    U[Shopper / admin browser] --> FE[React + Vite + Tailwind + Radix UI, Redux Toolkit]
    FE -->|REST + cookies| API[Express API]
    API --> DB[(MongoDB via Mongoose)]
    API --> CLD[Cloudinary image uploads]
    API --> PP[PayPal REST SDK, sandbox]
```

| Layer | Technology |
|---|---|
| Frontend | React 18, Vite, Tailwind CSS, Radix UI (shadcn), Redux Toolkit |
| Backend | Node.js, Express 4 |
| Database | MongoDB, Mongoose |
| Auth | JWT in HttpOnly cookies, bcryptjs |
| Media and payments | Cloudinary SDK, PayPal REST SDK |

## Source code

The source lives in the private companion repository `harsh-pandhe/e-commerce-store-core`, which has instructions to run it locally. It is archived too. If you'd like to read it, contact me below.

## Status

- Shelved December 2026. No further work planned.
- It was only ever run locally and as a paused Vercel front-end preview; it never took real orders or payments.
- History: [CHANGELOG.md](CHANGELOG.md).

## Contact

- **Author:** Harsh Pandhe
- **Portfolio:** https://harshpandhe.com
- **GitHub:** [@harsh-pandhe](https://github.com/harsh-pandhe)
- **Email:** harshpandhehome@gmail.com
