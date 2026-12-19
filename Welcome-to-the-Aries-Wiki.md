# Welcome to the Aries Wiki

**Aries** is a multi-vendor marketplace platform built as an **Nx 24** monorepo. It brings together a customer-facing storefront (**Dreircle**), a seller portal (**Aries Merchant Studio**), a central NestJS HTTP API gateway, TCP microservices for authentication, products, and utilities, and shared packages for contracts, UI components, database access, Redis, and error handling.

This **Home** page is the starting point for understanding the architecture, domain model, authentication design, developer workflow, and current status of the repository (`hejian911/aries`).

---

## System Architecture

All browser traffic communicates exclusively with `@aries/gateway-service` over HTTP (`/api`). The gateway handles CORS, rate limiting (`DynamicThrottlerGuard`), JWT verification (`JwtAuthGuard`), and HTTP cookie management, then dispatches typed commands to background NestJS microservices over TCP.

```mermaid
flowchart LR
  subgraph Web["Web Applications (Next.js 16 + React 19)"]
    FE["@aries/frontend<br/>Customer Storefront<br/>localhost:3000"]
    SUI["@aries/seller-ui<br/>Merchant Studio<br/>localhost:4200"]
  end

  subgraph Gateway["HTTP Edge (NestJS 12)"]
    GW["@aries/gateway-service<br/>localhost:8080/api<br/>Swagger: /api/api-docs<br/>JwtAuthGuard & Throttler"]
  end

  subgraph Services["TCP Microservices (NestJS 12)"]
    AUTH["@aries/auth-service<br/>TCP 127.0.0.1:6001"]
    PROD["@aries/product-service<br/>TCP 127.0.0.1:6002"]
    UTIL["@aries/utility-service<br/>TCP 127.0.0.1:6003"]
  end

  subgraph Infra["Data & External Services"]
    MONGO[("MongoDB<br/>Prisma 6")]
    REDIS[("Redis<br/>ioredis 6")]
    SMTP["SMTP Mail<br/>Nodemailer + EJS"]
    STRIPE["Stripe Connect<br/>Seller Payouts"]
  end

  FE -->|HTTP + Cookies| GW
  SUI -->|HTTP + Cookies| GW
  GW -->|TCP: AUTH_TCP_ROUTES| AUTH
  GW -->|TCP: PRODUCT_TCP_ROUTES| PROD
  GW -->|TCP: UTILITY_TCP_ROUTES| UTIL

  AUTH --> MONGO
  AUTH --> REDIS
  AUTH --> SMTP
  AUTH --> STRIPE
  PROD -.-> MONGO
```

---

## Repository Map

### Applications & Services (`apps/`)

| Project | Role | Address / Port | Debug Port |
| --- | --- | --- | --- |
| `@aries/frontend` | Customer-facing Next.js App Router storefront (`/login`, `/signup`, `/forgotPassword`) | `http://localhost:3000` | — |
| `@aries/seller-ui` | Seller portal & Merchant Studio (`/login`, `/signup`, `/forgotPassword`, `/dashboard`, `/dashboard/products/new`) | `http://localhost:4200` | — |
| `@aries/gateway-service` | Public HTTP API gateway (`@nestjs/platform-node`), Swagger UI, JWT guard, dynamic rate limiting, cookie issuer | `http://localhost:8080/api` | `9230` |
| `@aries/auth-service` | User & seller registration, 2-step OTP login, password reset, JWT issuance/refresh, shop creation, Stripe Connect links | `127.0.0.1:6001` (TCP) | `9229` |
| `@aries/product-service` | Product catalog microservice (`product_health`, list, detail, create/update/delete handlers) | `127.0.0.1:6002` (TCP) | `9231` |
| `@aries/utility-service` | Shared utility microservice (`utility_health`, `utility_get_data`) | `127.0.0.1:6003` (TCP) | `9232` |

### Shared Libraries (`packages/`)

| Package | Location | Responsibility |
| --- | --- | --- |
| `@aries/contracts` | `packages/contracts` | Shared `Role` enum (`user`, `seller`, `admin`) and centralized HTTP & TCP route constants (`AUTH_*`, `PRODUCT_*`, `UTILITY_*`) |
| `@aries/ui` | `packages/ui` | Shared React 19 UI primitives built on Base UI (`@base-ui/react`), Tailwind CSS 4, `class-variance-authority`, `lucide-react`, and `sonner` |
| `@aries/database` | `packages/database/prisma` | Singleton Prisma 6 client + MongoDB schema |
| `@aries/redis` | `packages/database/redis` | Shared `ioredis` client for OTP storage, cooldowns, and brute-force lockouts |
| `@aries/error-handler` | `packages/error-handler` | Domain `AppError` classes (`ValidationError`, `AuthError`, `ForbiddenError`, `NotFoundError`, `DatabaseError`, `RateLimitError`) and `TcpErrorFilter` |

### End-to-End Suites (`apps/*-e2e`)

| Suite | Runner | Target |
| --- | --- | --- |
| `@aries/frontend-e2e` | Playwright (Chromium, Firefox, WebKit) | Customer auth flows (`/login`, `/signup`, `/forgotPassword`) |
| `@aries/seller-ui-e2e` | Playwright (Chromium, Firefox, WebKit) | Seller auth, onboarding stepper, dashboard, and create-product navigation |
| `@aries/gateway-service-e2e` | Jest (HTTP) | `/api/health`, `/api/api-docs/`, `401` JWT guards, `/api/logout` cookie clearing |
| `@aries/auth-service-e2e` | Jest (TCP `6001`) | Auth TCP patterns and structured `TcpErrorFilter` responses |
| `@aries/product-service-e2e` | Jest (TCP `6002`) | Product TCP patterns and validation/auth/not-found responses |
| `@aries/utility-service-e2e` | Jest (TCP `6003`) | Utility TCP health and data patterns |

---

## Authentication & Session Design

Aries uses **two-step email OTP verification** for registration, login, and password reset, backed by Redis rate/cooldown controls and **role-isolated `HttpOnly` cookies** written exclusively by `@aries/gateway-service`.

```mermaid
sequenceDiagram
  participant Client as Web App (Axios apiClient)
  participant GW as Gateway (:8080)
  participant Auth as Auth Service (:6001)
  participant Redis as Redis
  participant DB as MongoDB

  Client->>GW: POST /api/login or /api/login-seller
  GW->>Auth: TCP { cmd: "login_user" | "login_seller" }
  Auth->>DB: Verify user & bcrypt password
  Auth->>Redis: Check cooldown/locks & store 6-digit OTP (5m TTL)
  Auth-->>GW: { requiresOtp: true, email }
  GW-->>Client: 200 OK (show OTP step)

  Client->>GW: POST /api/verify-login-otp { email, otp }
  GW->>Auth: TCP { cmd: "verify_login_otp" }
  Auth->>Redis: Validate & clear OTP
  Auth-->>GW: { accessToken, refreshToken, user, seller? }
  GW-->>Client: Set canonical HttpOnly cookies + strip raw tokens from body
```

### Key Auth Details

- **Role-scoped + standard cookies:** The gateway sets `user-access-token` / `user-refresh-token` or `seller-access-token` / `seller-refresh-token` alongside `access_token` / `refresh_token` (`HttpOnly; Secure; SameSite=None; Path=/; 7d`). This isolates customer and seller sessions on shared domains while keeping standard fallbacks compatible.
- **Automatic token refresh:** Both web apps configure an Axios `apiClient` response interceptor that catches `401` responses, queues concurrent requests during a single `/api/refresh-token` call, and retries once refreshed.
- **Rate limiting:** `DynamicThrottlerGuard` applies a 15-minute window with `100` requests for anonymous callers (by IP) and `1,000` requests for authenticated users (by user ID).

---

## Data Model (MongoDB + Prisma 6)

Defined in `packages/database/prisma/schema.prisma`:

```mermaid
erDiagram
  User ||--o| Seller : "can own"
  User ||--o{ ShopReview : "writes"
  Seller ||--o{ Shop : "operates"
  Shop ||--o{ ShopReview : "receives"

  User {
    ObjectId id PK
    string email UK
    string name
    string password
    Role role "USER | SELLER | ADMIN"
    string[] following
    Image avatar "embedded"
  }

  Seller {
    ObjectId id PK
    ObjectId userId FK
    string name
    string email UK
    string phone_number
    string stripeId
    boolean isVerified
  }

  Shop {
    ObjectId id PK
    ObjectId sellerId FK
    string name
    string bio
    string category
    Image avatar "embedded"
    Image coverBanner "embedded"
    float rating
  }

  ShopReview {
    ObjectId id PK
    ObjectId userId FK
    ObjectId shopId FK
    float rating
    string reviews
  }

  site_config {
    ObjectId id PK
    string[] categories
    json subCategories
  }
```

---

## API Surface Overview

Interactive OpenAPI documentation is generated on startup and served at `http://localhost:8080/api/api-docs`.

| Domain | Endpoints | Auth |
| --- | --- | --- |
| **Gateway & Diagnostics** | `GET /api/health`, `ALL /api/data` | Public |
| **User & Seller Auth** | `POST /api/register`, `/api/create-user`, `/api/create-seller`, `/api/login`, `/api/login-seller`, `/api/verify-login-otp`, `/api/forgot-password`, `/api/reset-password`, `/api/refresh-token`, `/api/logout` | Public |
| **Session & Onboarding** | `GET /api/current-user`, `GET /api/current-seller`, `POST /api/create-shop`, `POST /api/create-stripe-connect-account-link` | JWT Required |
| **Products** | `GET /api/products/health`, `GET /api/products`, `GET /api/products/:id` | Public |
| **Products (Mutations)** | `POST /api/products`, `PATCH /api/products/:id`, `DELETE /api/products/:id` | JWT Required |
| **Utility** | `GET /api/utility/health`, `ALL /api/utility/data` | Public |

---

## Technology Stack

| Layer | Technologies |
| --- | --- |
| **Monorepo & Build** | Nx 24, pnpm 12 (`pnpm@12.21.0`), Node.js 24, TypeScript 6, Webpack 5, SWC, ESLint 9, Prettier 3 |
| **Frontend** | Next.js 16 (App Router), React 19, Tailwind CSS 4, Base UI (`@base-ui/react`), shadcn, Lucide, Motion, Sonner |
| **State & Forms** | TanStack Query v5, TanStack Form + Zod 4, Zustand 5, Axios |
| **Backend** | NestJS 12 (`@nestjs/platform-node`, `@nestjs/microservices` TCP), `@nestjs/swagger`, `@nestjs/throttler`, `jsonwebtoken`, `bcrypt`, `nodemailer` + EJS, Stripe SDK v23 |
| **Data & Cache** | Prisma 6, MongoDB, Redis (`ioredis` 6) |
| **Testing & CI** | Jest 30, React Testing Library 16, Playwright (Chromium/Firefox/WebKit), GitHub Actions (`lint`, `test`, `build`, `typecheck`) |

---

## Quickstart for Developers

### 1. Install dependencies & configure `.env`

```sh
corepack enable
pnpm install --frozen-lockfile
```

Create a root `.env` file (gitignored) with:

- **Database & Cache:** `DATABASE_URL`, `REDIS_URL` (or `REDIS_HOST`, `REDIS_PORT`, `REDIS_USERNAME`, `REDIS_PASSWORD`, `REDIS_DATABASE`)
- **JWT Secrets:** `ACCESS_TOKEN_SECRET`, `REFRESH_TOKEN_SECRET`
- **Email (SMTP):** `SMTP_HOST`, `SMTP_PORT`, `SMTP_SERVICE`, `SMTP_USER`, `SMTP_PASS`
- **Stripe Connect:** `STRIPE_SECRET_KEY`, `STRIPE_REFRESH_URL`, `STRIPE_RETURN_URL`
- **Frontend API URL:** `NEXT_PUBLIC_SERVER_URI` (default `http://localhost:8080`)

### 2. Generate Prisma client & sync schema

```sh
pnpm db:generate
pnpm db:push
```

### 3. Run the full stack locally

```sh
pnpm dev
```

### 4. Verify quality gates

```sh
# CI targets (lint, unit tests, builds, typecheck)
pnpm exec nx run-many -t lint test build typecheck

# End-to-end suites (Playwright + Jest HTTP/TCP)
pnpm exec nx run-many -t e2e
```

---

## Current Project Status

| Area | Status | Notes |
| --- | --- | --- |
| **Auth, OTP, Cookies & Stripe Connect** | Implemented | Full gateway + `auth-service` + Redis + MongoDB + SMTP + unit & E2E coverage |
| **Customer Frontend (`@aries/frontend`)** | In Progress | `/login`, `/signup`, `/forgotPassword`, header, TanStack Query hooks & `apiClient` implemented; root `/` storefront home page pending |
| **Seller Portal (`@aries/seller-ui`)** | In Progress | Auth, 3-step onboarding wizard, Merchant Studio `/dashboard`, and `/dashboard/products/new` UI built; root `/` entry page & backend product persistence pending |
| **Product Service (`@aries/product-service`)** | Wired (TCP + Gateway) | TCP `6002` + `/api/products/*` proxy + validation/auth + unit & E2E tests live; Prisma `Product` model persistence next |
| **Utility Service (`@aries/utility-service`)** | Wired (TCP + Gateway) | TCP `6003` + `/api/utility/*` proxy + unit & E2E tests live; ready for `site_config` and utility features |

---

## Suggested Next Wiki Pages

As the wiki grows, consider splitting deep-dive topics into dedicated pages:

1. **Architecture & Microservices** — TCP messaging conventions, `TcpErrorFilter`, timeouts, and adding new NestJS services
2. **Authentication & Cookie Protocol** — Detailed cookie matrix, role elevation rules, and retired alias migration
3. **Database & Prisma Guide** — MongoDB Atlas setup, embedded types, `site_config`, and schema evolution
4. **Frontend & Design System** — `@aries/ui` tokens, TanStack Form/Query patterns, and Axios refresh handling
5. **Testing & CI Playbook** — Running Jest, Playwright, and Nx Cloud / GitHub Actions pipelines

 