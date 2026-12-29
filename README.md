<div align="center">

# E-Commerce Store — Full-Stack MERN Storefront & Admin Suite

**A full-stack MERN online shop with a customer storefront and an admin panel, Cloudinary image uploads and PayPal checkout.**

[![Showcase](https://img.shields.io/badge/showcase-portfolio%20project-blue.svg)](#what-it-does)
[![Status](https://img.shields.io/badge/demo-offline%20since%20Dec%202026-lightgrey.svg)](#status)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

</div>

## What it does

A complete online shop built end to end, from product catalogue to checkout to the admin back office:

- **Storefront:** product listing with filters and sorting, live search, product details, star ratings and reviews.
- **Cart and checkout:** cart saved per user, saved addresses, PayPal checkout, order history.
- **Admin panel:** add, edit and delete products with Cloudinary image upload, feature banners, order list and status updates.
- **Accounts:** register and sign in with JWT in an HttpOnly cookie and bcrypt-hashed passwords; admin and shopper roles.

## How it works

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

This public repository is the showcase: overview, architecture and changelog. The source lives in the private companion repository `harsh-pandhe/e-commerce-store-core`, which has instructions to run it locally. Recruiters and reviewers can ask for read access with the [access request template](.github/ISSUE_TEMPLATE/request_access.yml) or by email.

## Status

- Built as a portfolio project; it ran locally with a Vercel front-end preview and never took real orders.
- The preview was switched off in December 2026 and there's no further development planned; the code and docs stay here as a showcase.
- History: [CHANGELOG.md](CHANGELOG.md).

## Contact

- **Author:** Harsh Pandhe
- **Portfolio:** https://harshpandhe.com
- **GitHub:** [@harsh-pandhe](https://github.com/harsh-pandhe)
- **Email:** harshpandhehome@gmail.com
