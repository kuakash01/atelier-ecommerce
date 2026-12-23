# Project Synopsis: Atelier & Co. — Full-Stack Luxury E-Commerce Platform

> **Project Type:** Academic Mini-Project (Full-Stack Web Application)  
> **Project Name:** Atelier & Co. (`ecom-fullstack`)  
> **Prepared By:** [Student Name / Roll No.]  
> **Guided By:** [Faculty Guide Name]  
> **Department / Institution:** [Department & College Name]  
> **Date:** December 2026  

---

## 1. Abstract

**Atelier & Co.** is a full-stack luxury fashion e-commerce platform built with **Next.js 15 (App Router)**, **React 19**, **TypeScript**, **Tailwind CSS v4**, **Express.js 5.1**, and **MongoDB (Mongoose 8.13)**. The application unifies a high-aesthetic customer storefront and a comprehensive Administration & Content Management Portal under a single origin (`localhost:3000`) by mounting the Express REST API inside Next.js via a catch-all API handler (`src/pages/api/[[...all]].js`).

The platform addresses key real-world e-commerce engineering challenges: multi-variant SKU inventory management with color-specific Cloudinary media galleries, price-slab-based GST tax computation, seamless guest-to-authenticated cart synchronization, passwordless and OTP-verified onboarding via Brevo transactional email, dual-mode checkout (Razorpay online payments with HMAC-SHA256 verification and webhooks + Cash on Delivery), and an isolated dual-token cookie authentication system (`user_token` vs. `admin_token`) that prevents session collisions between customers and administrators.

---

## 2. Introduction & Problem Statement

Modern online fashion retailers face several operational and technical bottlenecks when building scalable storefronts:

1. **Fragmented Storefront & Admin Operations:** Maintaining separate frontend and backend deployments introduces CORS complexity, duplicate configuration, and synchronization lag.
2. **Complex Apparel Variants & Pricing:** Fashion products require color × size variant matrices, per-color photo galleries, automatic stock fallback for default thumbnails, and compliant GST/tax breakdowns.
3. **Cart Abandonment During Guest Browsing:** Visitors who add items before logging in often lose their cart after authentication unless local state is merged securely with persistent server carts.
4. **Session Hijacking & Collision Risks:** Single-token designs frequently cause admin sessions to overwrite or collide with storefront customer sessions on the same domain.
5. **Unreliable Payment State Handling:** Client-side payment modal closures or network drops can leave orders permanently stuck in `pending` states without server-side verification, webhooks, and stale-order expiration.

---

## 3. Objectives

- **Unified Full-Stack Architecture:** Deliver both SSR/CSR storefront pages and RESTful Express APIs from one cohesive Next.js + Node.js codebase.
- **Luxury Editorial Storefront:** Implement a responsive, dark/light-theme storefront featuring dynamic announcement bars, hero carousels, curated dress-style collections, multi-attribute shop filtering, and printable GST tax invoices.
- **Enterprise Admin Portal & CMS:** Provide real-time executive analytics (KPIs & 12-month revenue charts), order fulfillment lifecycle controls, multi-variant product/gallery builders, category hierarchy trees, and dynamic promotional banners.
- **Secure Isolated Authentication:** Enforce separate HTTP-only cookie sessions for customers (`user_token`) and admins (`admin_token`), backed by database-persisted token revocation and multi-tier route guards.
- **End-to-End Transaction Integrity:** Support price-slab GST calculation, guest cart merging, Razorpay signature + webhook verification, and automatic 20-minute expiration for abandoned online checkouts.

---

## 4. Technology Stack

| Layer | Technologies Used | Purpose |
| :--- | :--- | :--- |
| **Frontend Framework** | Next.js 15.5 (App Router), React 19, TypeScript 5.9 | Hybrid SSR/CSR routing, layouts, edge middleware, and type safety |
| **Styling & UI** | Tailwind CSS v4, Shadcn UI, `@base-ui/react`, Lucide Icons, Framer Motion | Luxury editorial UI, dark/light mode, accessible sheets/dialogs/tables |
| **State & Data UI** | Redux Toolkit 2.7, `@tanstack/react-table`, Recharts 3.10, `@dnd-kit`, `react-range` | Auth/theme state, sortable admin tables, revenue charts, drag-and-drop, price sliders |
| **Forms & Validation** | `react-hook-form`, Zod, Joi | Client-side form handling and server-side request validation |
| **Backend API** | Node.js, Express.js 5.1, `cookie-parser`, `dotenv` | Modular REST API mounted inside Next.js (`src/pages/api/[[...all]].js`) |
| **Database & ODM** | MongoDB, Mongoose 8.13 | Document schemas, aggregation pipelines, and lifecycle hooks |
| **Security & Auth** | `jsonwebtoken` (JWT), `bcryptjs` | Signed session tokens, DB token tracking, salted password hashing |
| **Media Pipeline** | Multer (memory/stream), Streamifier, Cloudinary 2.7 | Multi-image upload (up to 10 images per color gallery) & CDN hosting |
| **Payments** | Razorpay SDK 2.9 + `node:crypto` | Online checkout order creation, HMAC-SHA256 verification & webhooks |
| **Transactional Email** | Brevo (`@getbrevo/brevo` 3.0) | Branded HTML 6-digit OTP emails for registration & passwordless sign-in |

---

## 5. System Architecture

```
                         ┌───────────────────────────────────────────────┐
                         │                CLIENT BROWSER                 │
                         │   Storefront (/)         Admin Portal (/admin)│
                         │   user_token cookie      admin_token cookie   │
                         └──────────────┬──────────────────┬─────────────┘
                                        │                  │
                         ┌──────────────▼──────────────────▼─────────────┐
                         │         NEXT.JS 15 APP ROUTER & EDGE          │
                         │  • src/middleware.ts (guards /admin/*)        │
                         │  • src/app/admin/layout.tsx (client verify)   │
                         │  • src/pages/api/[[...all]].js (API Bridge)   │
                         └──────────────────────┬────────────────────────┘
                                                │
                         ┌──────────────────────▼────────────────────────┐
                         │        EXPRESS.JS 5.1 BACKEND ENGINE          │
                         │        (src/server/app.js & routes/index.js)  │
                         │  • verifyToken (route-aware cookie selection) │
                         │  • roleCheck("admin")                         │
                         │  • Controllers, Pricing & Validation          │
                         └──┬───────────┬───────────────┬───────────┬────┘
                            │           │               │           │
                            ▼           ▼               ▼           ▼
                       ┌─────────┐ ┌──────────┐ ┌────────────┐ ┌─────────┐
                       │ MongoDB │ │Cloudinary│ │  Razorpay  │ │  Brevo  │
                       │ (15     │ │ (Media   │ │  (Gateway  │ │  (OTP   │
                       │ Models) │ │   CDN)   │ │ & Webhooks)│ │  Email) │
                       └─────────┘ └──────────┘ └────────────┘ └─────────┘
```

### Key Architectural Highlights
1. **Single-Origin API Mounting:** `src/pages/api/[[...all]].js` connects to MongoDB via `connectDB()` and delegates all `/api/*` traffic to the Express router with `bodyParser: false` so Express and Multer handle JSON and multipart file streams natively.
2. **Route-Aware Authentication (`verifyToken.js`):** Automatically inspects `req.originalUrl` / `req.baseUrl` / `req.path`:
   - Requests targeting `/admin` extract `admin_token` (or `adminToken`) and strictly enforce `user.role === "admin"`.
   - Storefront requests extract `user_token` (or `token`).
   - Every token is verified against `User.tokens` in MongoDB, enabling instant server-side session revocation on sign-out.

---

## 6. Database Design (15 Mongoose Models)

Located in `src/server/models/`:

| Model | File | Key Fields & Relationships |
| :--- | :--- | :--- |
| **User** | `user.model.js` | `name`, `email` (unique), `password` (bcrypt), `role` (`customer` \| `admin`), `tokens[]`, `profilePicture` |
| **Product** | `product.model.js` | `title`, `description`, `thumbnail`, `defaultVariantId`, `category` (ref `Category`), embedded `variants[]` (`color`, `size`, `price`, `mrp`, `quantity`, `sku`, `gstRate`, `basePrice`, `gstAmount`), embedded `colorGalleries[]`, `newArrival`, `searchTags[]`, `filterTags[]`, `rating`, `isDeleted` |
| **Category** | `categories.model.js` | `name`, `description`, `parent` (self-ref `Category`), `slug` (unique), `image` (`url`, `public_id`) |
| **Cart & CartItem** | `cart.model.js`, `cartItem.model.js` | `Cart`: `user`, `items[]` (ref `CartItem`); `CartItem`: `cart`, `product`, `variant`, `quantity`, `user` |
| **Order** | `order.model.js` | `user`, `orderId` (unique), snapshot `items[]` (with price, MRP, GST breakdown, gallery, size, quantity), `status` (`pending`, `confirmed`, `processing`, `shipped`, `delivered`, `cancelled`, `returned`), `address`, `priceSummary`, `paymentDetails` (`online` \| `cod`, `transactionId`, `paymentId`, `status`) |
| **Address** | `address.model.js` | `user`, `fullName`, `phone`, `alternatePhone`, `addressLine1/2`, `landmark`, `city`, `state`, `country`, `pincode` (Indian 6-digit regex), `addressType` (`home`, `work`, `other`), `isDefault` |
| **Tax** | `tax.model.js` | Price-slab GST rules: `name`, `minPrice`, `maxPrice`, `rate`, `isActive` |
| **Setting** | `setting.model.js` | Store checkout rules: `freeDeliveryAbove` (default ₹500), `deliveryCharge` (default ₹50), `maxDiscount` |
| **Announcement** | `announcement.model.js` | `items[]` (`text`, `link`), `backgroundColor`, `textColor`, `isActive`, `autoplaySpeed` |
| **CarouselImage** | `carouselImage.model.js` | `desktopImage`, `mobileImage`, `position`, `status`, `redirectType` (`product`, `category`, `filter`, `landing`, `external`), `redirectValue` |
| **Color & Size** | `colors.model.js`, `size.model.js` | `Color`: `colorName`, `colorHex`; `Size`: `sizeName`, `sizeValue` |
| **Review & Rating** | `review.model.js`, `rating.model.js` | `user`, `product`, `review` / `rating` (1–5) |

*Notable Schema Automation:* `Product` includes a `pre("save")` Mongoose hook that automatically locates the first in-stock variant (`quantity > 0`), assigns `defaultVariantId`, and sets the product `thumbnail` from the matching `colorGalleries` entry.

---

## 7. Functional Modules

### 7.1 Customer Storefront (`/`)
- **Editorial Landing Page:** Hero Carousel (desktop & mobile media), Curated Categories, New Arrivals, Curated By Dress Code (`Metropolitan Casual`, `Architectural Formal`, `Evening & Occasion`, `Performance Athleisure`), Signature Bestsellers, and Client Reviews.
- **Dynamic Multi-Announcement Bar:** Fetches active announcements from `/api/announcement`, cycles items with configurable `autoplaySpeed`, pause-on-hover, pagination dots, and `sessionStorage` dismissal.
- **Catalog & Multi-Attribute Filtering (`/shop` & `/[slug]`):** Filter by category hierarchy, color swatches, size tags, dress-style type, search query, and dual-thumb `react-range` price slider, with sorting.
- **Product Detail Page (`/products/[productId]`):** Interactive color-wise image gallery switching, real-time variant stock/SKU availability, MRP discount display, and dual **Add to Cart** / **Buy Now** actions.
- **Guest & Persistent Cart (`/cart`):** Unauthenticated visitors manage a `localStorage` cart backed by `/api/cart/guest`; upon sign-in, `/api/cart/guest/sync` merges items seamlessly into MongoDB.
- **Checkout & Order Lifecycle (`/checkout`, `/profile/orders`):** Default & multi-address selection, GST-inclusive price breakdown, Razorpay modal or COD order placement, shipment status tracking, and printable GST Tax Invoices (`/profile/orders/[orderId]/invoice`).

### 7.2 Administration Portal (`/admin`)
- **Executive Dashboard (`/admin/dashboard`):** Live MongoDB aggregations for Total Revenue, Order Count, Active Products, Registered Customers, 12-month Revenue & Order AreaChart (Recharts), Top Selling Products, and Recent Orders.
- **Product & Multi-Variant Builder (`/admin/products`):** Create/edit products, auto-generate SKUs (`COLOR-SIZE-COUNT`), auto-compute `basePrice` and `gstAmount` from active `Tax` slabs, upload up to 10 images per color gallery to Cloudinary, and toggle `newArrival`.
- **Order Processing (`/admin/orders`):** Searchable, filterable, paginated order management with status counts (`all`, `pending`, `confirmed`, `processing`, `shipped`, `delivered`, `cancelled`, `returned`), order detail drawer, and admin printable invoice (`/admin/orders/[id]/invoice`).
- **Storefront CMS & Masters:**
  - **Announcement Bar Manager (`/admin/announcement`):** Multi-message reordering, destination link builder, 6 luxury color presets + custom picker, and live interactive preview.
  - **Hero Carousel Manager (`/admin/carousel`):** Desktop/mobile image pairs, ordering, status toggle, and redirect targets.
  - **Category Tree (`/admin/category`), Colors (`/admin/colors`), Sizes (`/admin/sizes`), & Tax Slabs (`/admin/tax`).**

---

## 8. Security & Payment Integrity

- **3-Tier Admin Protection:**
  1. **Next.js Edge Middleware (`src/middleware.ts`):** Blocks unauthenticated requests to `/admin/*` (except `/admin/signin`) before rendering.
  2. **Client Layout Guard (`src/app/admin/layout.tsx`):** Verifies admin identity via `/api/admin/auth/me` before revealing admin UI.
  3. **API Middleware (`verifyToken.js` + `roleCheck.js`):** Enforces `admin_token` cookie + DB token existence + `role === "admin"`.
- **OTP & Password Security:** 6-digit OTP verification via Brevo for both registration (`/register-otp` → `/register`) and passwordless login (`/send-otp` → `/verify-otp`), plus bcrypt password hashing.
- **Payment Resilience:**
  - Razorpay orders are verified server-side using HMAC-SHA256 (`razorpay_order_id|razorpay_payment_id`).
  - Server-to-server webhook (`/api/orders/webhook`) handles asynchronous `payment.captured`, `order.paid`, and `payment.failed` events.
  - `autoExpireStaleOrders()` automatically cancels unverified online orders older than 20 minutes.

---

## 9. Limitations & Future Enhancements

| Current Scope / Limitation | Planned Future Enhancement |
| :--- | :--- |
| OTPs stored in in-memory `otpStore` object (`auth.controller.js`) | Migrate OTP storage to **Redis** with TTL for multi-instance scaling |
| `maxDiscount` setting exists without promo-code redemption UI | Build full **Coupon & Promo Code Engine** with percentage/flat rules |
| `Review` & `Rating` models exist on backend | Complete interactive storefront **Customer Reviews & Wishlist** flows |
| Manual testing during development | Add **Jest / Playwright** automated unit, API, and E2E test suites |
| Static shipping status updates by admin | Integrate **Courier Tracking Webhooks** & automated invoice PDF emails |

---

## 10. Conclusion

**Atelier & Co.** demonstrates how a modern full-stack TypeScript and Node.js architecture can deliver production-grade e-commerce capabilities—combining editorial UI/UX, multi-variant inventory with cloud media management, automated GST slab computation, resilient payment verification, and strict role-isolated security—within a clean, maintainable single-origin Next.js + Express codebase.
