# Technology & Infrastructure Inventory

Consolidated technology stack inventory across company and client projects, sourced from repository technical records, project READMEs, and GitHub tech stack snapshots.

> [!NOTE]
> Items with incomplete repository details (such as unspecified project names or minimal stack records) are marked `Pending confirmation` per company governance rules.

## Project Summary

| Project / Repository | Primary Stack | Hosting / Deployment | Source |
| :--- | :--- | :--- | :--- |
| **Soora** | Next.js 13.5.1, React 18.2.0, TypeScript, Tailwind CSS, Express.js, Firebase RTDB, Redis | Netlify | Repository technical records |
| **tsk-crm** | Next.js 15, React 19, TypeScript, Tailwind CSS 3, shadcn/ui, Firebase RTDB, Nodemailer | Vercel (Hobby tier), Vercel Cron | Repository technical records |
| **JanaNayagam CM Macro-Governance Dashboard** | React, Tailwind CSS, lucide-react, framer-motion | Pending confirmation | Project technical summary |
| **Lovable Project** *(name not specified in README)* | Vite, TypeScript, React, shadcn-ui, Tailwind CSS | Lovable, GitHub | Project README |
| **cityprodriver** | Vite, TypeScript, React, shadcn-ui, Tailwind CSS | Lovable, GitHub | Project README |
| **Village Owner** | HTML | Pending confirmation | Owner tech stack note |
| **tagverseiio-png/lentoneweb** | TypeScript, Next.js, npm, ESLint | Pending confirmation | GitHub Tech Stack snapshot |
| **tagverseiio-png/elephant_production** | JavaScript, Next.js, npm, ESLint, Claude Code (`AGENTS.md`) | Pending confirmation | GitHub Tech Stack snapshot |
| **tagverseiio-png/tagverse_web** | TypeScript, Next.js, Tailwind CSS, npm, Claude Code | Pending confirmation | GitHub Tech Stack snapshot |
| **tagverseiio-png/Tagverse_crm** | TypeScript, Next.js, Tailwind CSS, PostCSS, Docker, npm, ESLint, Claude Code (`AGENTS.md`) | Pending confirmation | GitHub Tech Stack snapshot |

---

## 1. Soora

Sourced from repository technical records (`package.json`, `backend/package.json`, `netlify.toml`, `backend/.env.example`, `.env.local.example`, `components.json`).

### Application Stack

| Layer | Technology | Version / Spec | Source Record |
| :--- | :--- | :--- | :--- |
| **Runtime** | Node.js | `>=26.0.0` (Netlify `NODE_VERSION = "26"`) | `package.json`, `backend/package.json`, `netlify.toml` |
| **Frontend Framework** | Next.js (App Router) | `13.5.1` | `package.json` |
| **UI Library** | React / React DOM | `18.2.0` | `package.json` |
| **Language** | TypeScript | `5.2.2` (Frontend) / `5.3.3` (Backend) | `package.json`, `backend/package.json` |
| **Styling & Components** | Tailwind CSS, Radix UI (`@radix-ui/react-*`), `tailwindcss-animate`, `lucide-react` | Tailwind `3.3.3` | `package.json`, `components.json` |
| **Forms & Validation** | `react-hook-form`, `zod`, `@hookform/resolvers` | `^7.53.0` / `^3.23.8` / `^3.9.0` | `package.json` |
| **Backend Framework** | Express.js | `^4.18.2` | `backend/package.json` |
| **Authentication** | JSON Web Tokens (`jsonwebtoken`) | `^9.0.2` | `backend/package.json`, `backend/.env.example` |
| **API Middleware** | `cors`, `compression`, `express-rate-limit`, `express-validator` | — | `backend/package.json` |

### Data & Infrastructure

| Component | Technology | Purpose | Source Record |
| :--- | :--- | :--- | :--- |
| **Primary Database** | Firebase Realtime Database (`firebase` client SDK `^13.4.0`) | Application data persistence | `package.json`, `backend/.env.example` |
| **Cache & Sessions** | Redis (`ioredis` `^5.3.2`) | Caching and session storage | `backend/package.json`, `backend/.env.example` |
| **Frontend Hosting** | Netlify (`@netlify/plugin-nextjs` `^5.15.1`) | Next.js build (`npx next build`) and hosting | `netlify.toml`, `package.json` |

### Third-Party Services & Integrations

| Service | Integration | Region / Purpose | Source Record |
| :--- | :--- | :--- | :--- |
| **Stripe** | `stripe` (`^14.9.0`) | Payment processing (`SGD`) | `backend/package.json`, `backend/.env.example`, `.env.local.example` |
| **Lalamove API** | REST API (`LALAMOVE_BASE_URL`) | On-demand delivery logistics (`SG`) | `backend/.env.example` |
| **Email Delivery** | `nodemailer` (`^6.9.7`) & Company Mail Service (`MAIL_SERVICE_URL`) | Transactional emails (`noreply@soora.sg`) | `backend/package.json`, `backend/.env.example` |
| **Unsplash** | `unsplash-js` (`^7.0.0`) | Media / imagery | `package.json` |

### Development & Quality Tooling
- **Linting & Type Checking:** ESLint (`8.49.0`, `eslint-config-next` `13.5.1`), `tsc --noEmit` (`package.json`)
- **Backend Dev & Testing:** `nodemon` (`^3.0.2`), `ts-node` (`^10.9.2`), smoke test script (`scripts/smoke-test.js`) (`backend/package.json`)

---

## 2. tsk-crm (White-Labelled CRM)

### Frontend (`crm-frontend`)
- Next.js 15 (App Router)
- React 19
- TypeScript
- Tailwind CSS 3
- shadcn/ui
- `next-themes`
- `@hello-pangea/dnd`
- Recharts
- jsPDF
- Firebase client SDK (Authentication and Realtime Database)
- Zod

### Backend (`crm-backend`)
- Next.js 15 Route Handlers (API only)
- TypeScript
- `firebase-admin`
- `googleapis`
- Nodemailer (Gmail SMTP)
- Zod
- `tsx` (test runner and seed scripts)

### Database
- Firebase Realtime Database (org-scoped under `/orgs/{orgId}`)
- `database.rules.json` (Firebase security rules)

### Authentication & Security
- Firebase Authentication (Google and Email/Password)
- Firebase ID token verification (Bearer token)
- Google OAuth 2.0
- AES-256-GCM (refresh token encryption)
- HMAC-signed OAuth state
- CORS restricted to the frontend origin

### Integrations
- Google Calendar API
- Gmail SMTP (notifications and daily digest)
- MCP server (Streamable HTTP, JSON-RPC 2.0, protocol `2025-06-18`)
- MCP OAuth (RFC 8414 discovery, authorization code with refresh token rotation)
- Social platform integrations (Facebook/Instagram, LinkedIn, X, YouTube): stubbed

### Hosting & Deployment
- Vercel (Hobby tier), two separate projects: `crm-frontend` and `crm-backend`
- Vercel Cron (daily: `/api/automations/overdue` and `/api/automations/digest`)
- Firebase CLI (database rules deployment)
- Production frontend: `https://crm.thesimplekrew.com`

### Tooling
- npm
- Node.js
- Git

---

## 3. JanaNayagam CM Macro-Governance Dashboard

### Frontend
- React
- Tailwind CSS
- `lucide-react`
- `framer-motion`

*(Backend, hosting, and tooling details: Pending confirmation.)*

---

## 4. Lovable Project *(Name Not Specified in README)*

### Frontend
- Vite
- TypeScript
- React
- shadcn-ui
- Tailwind CSS

### Tooling
- Node.js
- npm

### Hosting & Deployment
- Lovable (Share -> Publish)
- GitHub

*(Official project name: Pending confirmation.)*

---

## 5. cityprodriver

### Frontend
- Vite
- TypeScript
- React
- shadcn-ui
- Tailwind CSS

### Development & Deployment
- Lovable
- Node.js
- npm
- Git / GitHub

---

## 6. Village Owner

### Frontend
- HTML

*(Full stack, hosting, and repository details: Pending confirmation.)*

---

## 7. GitHub Repositories (`tagverseiio-png`)

Sourced from GitHub repository Tech Stack snapshots.

### `tagverseiio-png/lentoneweb`
- **Language / Framework:** TypeScript, Next.js
- **Tooling & Docs:** npm, ESLint, `README`

### `tagverseiio-png/elephant_production`
- **Language / Framework:** JavaScript, Next.js
- **Tooling & Docs:** npm, ESLint, Claude Code, `AGENTS.md`, `README`

### `tagverseiio-png/tagverse_web`
- **Language / Framework:** TypeScript, Next.js, Tailwind CSS
- **Tooling:** npm, Claude Code

### `tagverseiio-png/Tagverse_crm`
- **Language / Framework:** TypeScript, Next.js, Tailwind CSS, PostCSS
- **Infrastructure & Tooling:** Docker, npm, ESLint, Claude Code, `AGENTS.md`, `README`
