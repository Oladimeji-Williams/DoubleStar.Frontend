<div align="center">

# ⭐ DoubleStar Frontend

![CI](https://github.com/Oladimeji-Williams/DoubleStar.Frontend/actions/workflows/ci.yml/badge.svg)
![Angular](https://img.shields.io/badge/Angular-Nx-DD0031?logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-CSS-06B6D4?logo=tailwindcss&logoColor=white)
![Vitest](https://img.shields.io/badge/tested%20with-Vitest-6E9F18?logo=vitest&logoColor=white)
![Cloudflare Pages](https://img.shields.io/badge/Cloudflare-Pages-F38020?logo=cloudflare&logoColor=white)

**Three Angular apps in one Nx monorepo: a public marketing site, a customer shop, and a staff back office for a phone and gadget business.**

[Live demo](#-live-demo) · [Apps](#-apps) · [Architecture](#-architecture) · [Getting started](#-getting-started) · [Testing](#-testing-and-ci) · [Deployment](#-deployment)

</div>

---

## 📖 About

This is the frontend half of **DoubleStar**, a platform for a business that sells and repairs phones and electronic gadgets. The backend is a modular-monolith ASP.NET API in a separate repository: **[DoubleStar.Backend](https://github.com/Oladimeji-Williams/DoubleStar.Backend)**.

The workspace is organised so that each app stays thin and the real work lives in reusable libraries: one feature library per business area, plus shared authentication and UI building blocks.

## 🌐 Live demo

| App | Purpose | Link |
|---|---|---|
| **Marketing site** | Public landing site | https://doublestar-marketing.pages.dev |
| **Customer app** | Shop, orders, repair requests, reviews | https://doublestar-customer.pages.dev |
| **Staff app** | Back office for staff and admins | https://doublestar-staff.pages.dev |

> **⏱ First load can take up to a minute.** The API runs on a free Render instance that sleeps when idle. Open https://doublestar-api.onrender.com/health once to wake it, then use the apps normally.

**Demo accounts** (sandbox data only, payments run in test mode):

| Role | Email | Password |
|---|---|---|
| Staff / Admin | `<add-demo-staff-email>` | `<add-demo-password>` |
| Customer | `<add-demo-customer-email>` | `<add-demo-password>` |

## 📸 Screenshots

<!-- Replace with your own images, e.g. docs/screenshots/customer-home.png -->

| Customer app | Staff app |
|---|---|
| _add screenshot_ | _add screenshot_ |

## 📱 Apps

| App | Project name | Dev port | What it does |
|---|---|---|---|
| **Staff** | `doublestar-staff` | 4200 | Back office for managing catalog, stock, sales, orders, repairs and reviews |
| **Customer** | `doublestar-customer` | 4201 | Storefront with product pages, reviews, repair requests, email sign-in and email confirmation |
| **Marketing** | `doublestar-marketing` | 4202 | Public landing site that links customers into the shop |

## ✨ Highlights

- **Nx monorepo** with three apps and shared libraries, so features are written once and reused
- **Lazy-loaded routes**: each feature loads on demand, which keeps the initial bundles small (about 100 kB transferred for the main bundle)
- **Token-based authentication** with an HTTP interceptor that attaches the access token and, on a `401`, refreshes it once and retries the request, even when several requests fail at the same moment
- **Route guards** and a current-user store for role-aware navigation
- **Environment-based configuration** for local and production API addresses
- **Bot protection** with Cloudflare Turnstile on public forms
- **Tests with Vitest** on the shared authentication code and the staff app shell, run in CI on every push

## 🏗 Architecture

```mermaid
flowchart TB
    subgraph Apps
        S[doublestar-staff]
        C[doublestar-customer]
        M[doublestar-marketing]
    end
    subgraph Feature libraries
        F[catalog · customers · inventory · sales · orders<br/>repairs · payments · notifications · reviews · reporting]
        SH[shell · auth · staff]
    end
    SHARED[shared<br/>auth interceptor · guards · token storage · API tokens]
    API[(DoubleStar API<br/>ASP.NET on Render)]

    S & C & M --> F
    S & C & M --> SH
    F --> SHARED
    SH --> SHARED
    SHARED -- HTTPS --> API
```

### Repository layout

```
DoubleStar.Frontend/
├── apps/
│   ├── doublestar-staff/        # Back office
│   ├── doublestar-customer/     # Shop
│   └── doublestar-marketing/    # Public site
├── libs/
│   ├── shared/                  # Auth interceptor, guards, token storage, API tokens
│   ├── auth/  shell/  staff/    # Sign-in flows, app shell, staff area
│   ├── catalog/  customers/  inventory/  sales/  orders/
│   ├── orders-data-access/  repairs/  payments/
│   └── notifications/  reviews/  reporting/
├── nx.json
└── vitest.config.mts
```

Feature libraries mirror the backend modules, so a change in one business area usually touches one backend module and one frontend library.

## 🧰 Tech stack

| Area | Technology |
|---|---|
| Framework | Angular, TypeScript |
| Monorepo | Nx |
| Styling | Tailwind CSS |
| Testing | Vitest with jsdom |
| Linting | ESLint |
| Bot protection | Cloudflare Turnstile |
| CI | GitHub Actions |
| Hosting | Cloudflare Pages |

## 🚀 Getting started

### Prerequisites

- [Node.js](https://nodejs.org) 22 (LTS) and npm
- The API running locally (see [DoubleStar.Backend](https://github.com/Oladimeji-Williams/DoubleStar.Backend)), or point the apps at the hosted API

### Install and run

```bash
git clone https://github.com/Oladimeji-Williams/DoubleStar.Frontend.git
cd DoubleStar.Frontend
npm install

npx nx serve doublestar-staff       # http://localhost:4200
npx nx serve doublestar-customer    # http://localhost:4201
npx nx serve doublestar-marketing   # http://localhost:4202
```

### Configuration

Each app has two environment files in `src/environments/`:

| File | Used for | API address |
|---|---|---|
| `environment.development.ts` | `nx serve` | `http://localhost:5138/api/v1` |
| `environment.ts` | production builds | the hosted API, ending in `/api/v1` |

Typical keys:

| Key | Purpose |
|---|---|
| `apiBaseUrl` | Base address of the API, including `/api/v1` |
| `siteUrl` | The app's own public address |
| `customerAppUrl` | Address of the customer app (used by the marketing site) |
| `turnstileSiteKey` | Cloudflare Turnstile site key (public by design) |

The API only accepts requests from allow-listed origins, so when you change an app's URL, add it to `Cors__AllowedOrigins` on the backend.

### Useful commands

```bash
npx nx build doublestar-staff --configuration=production   # production build
npx nx test shared                                         # tests for one project
npx nx run-many -t lint test build                         # everything CI runs
npx nx graph                                               # visualise the dependency graph
```

## ✅ Testing and CI

Every push and pull request runs GitHub Actions: install, then lint, test and build for all 18 projects. The workflow is in `.github/workflows/ci.yml`.

- Unit tests use **Vitest** with the Angular testing utilities
- The authentication interceptor is covered by tests for header attachment, public endpoints and the refresh-and-retry flow
- Libraries without tests yet are allowed to pass (`passWithNoTests`), so adding tests is incremental

## ☁️ Deployment

Each app is built as a static site and hosted on **Cloudflare Pages**. A `_redirects` file (`/* /index.html 200`) makes Angular routing work on refresh.

```bash
npx nx build doublestar-staff --configuration=production
echo '/* /index.html 200' > dist/apps/doublestar-staff/browser/_redirects
npx wrangler pages deploy dist/apps/doublestar-staff/browser \
  --project-name doublestar-staff --branch main
```

Repeat for `doublestar-customer` and `doublestar-marketing`.

The customer and marketing apps are deployed as client-side builds, because Cloudflare Pages serves static files only.

## 🗺 Roadmap

- [ ] Add screenshots and a short demo video
- [ ] Deploy to Cloudflare Pages automatically from GitHub Actions
- [ ] Add tests to the feature libraries that have none yet
- [ ] Migrate Vitest and Vite plugins off the Nx-deprecated helpers
- [ ] Accessibility and performance audit (Lighthouse)

## 👤 Author

**Oladimeji Williams**
Software engineer and data analytics professional, with a focus on digital transformation and data-driven systems.

- GitHub: [@Oladimeji-Williams](https://github.com/Oladimeji-Williams)
- LinkedIn: [Oladimeji Williams](https://linkedin.com/in/williamsoladimeji)
- Email: [oladimejiwilliams@outlook.com](mailto:oladimejiwilliams@outlook.com)

---

<div align="center">

If you like this project, a ⭐ on the repo is appreciated.

</div>
