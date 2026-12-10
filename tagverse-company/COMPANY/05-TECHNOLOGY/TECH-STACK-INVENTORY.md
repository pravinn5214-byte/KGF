# Technology & Infrastructure Inventory

Consolidated technology stack inventory across company and client projects, sourced from repository technical records, project READMEs, and GitHub tech stack snapshots.

> [!NOTE]
> All project entries follow a standardized 7-layer structure (`Frontend`, `Backend`, `Database & Storage`, `Authentication & Security`, `Integrations & Services`, `Hosting & Deployment`, `Tooling & Quality`). Incomplete or unverified fields are marked `Pending confirmation` per company governance rules.

## Project Summary

| Project / Repository | Primary Stack | Hosting / Deployment | Source |
| :--- | :--- | :--- | :--- |
| **Soora** | Next.js 13.5.1, React 18.2.0, TypeScript, Tailwind CSS, Express.js, Firebase RTDB, Redis | Netlify | Repository technical records |
| **tsk-crm** | Next.js 15, React 19, TypeScript, Tailwind CSS 3, shadcn/ui, Firebase RTDB, Nodemailer | Vercel (Hobby tier), Vercel Cron | Repository technical records |
| **JanaNayagam CM Macro-Governance Dashboard** | React, Tailwind CSS, `lucide-react`, `framer-motion` | Pending confirmation | Project technical summary |
| **Lovable Project** *(name not specified in README)* | Vite, TypeScript, React, shadcn-ui, Tailwind CSS | Lovable, GitHub | Project README |
| **cityprodriver** | Vite, TypeScript, React, shadcn-ui, Tailwind CSS | Lovable, GitHub | Project README |
| **Village Owner** | HTML | Pending confirmation | Owner tech stack note |
| **havefun** | Vite, TypeScript, React, shadcn-ui, Tailwind CSS | Lovable, GitHub | Project technical summary |
| **mix_masters** | React, Vite, JavaScript, ESLint, Babel/SWC | Pending confirmation | Project technical summary |
| **Lentone CRM** | Next.js (App Router), React, TypeScript, shadcn/ui, SWR, Firebase RTDB & Auth, Expo | Vercel, Firebase CLI | Project technical summary |
| **EVM CENEMAS** | Next.js, React, Geist (`next/font`), `create-next-app` | Vercel | Project technical summary |
| **TSK CRM** *(Next.js / Geist)* | Next.js, React, Geist (`next/font`), `create-next-app` | Vercel | Project technical summary |
| **elephant_production_global** | Next.js 13, React 18, TypeScript, Tailwind CSS 3, Radix UI, Framer Motion, Zod, Pictime | Netlify | Project technical summary |
| **crm-landing-page** | Next.js 14, React 18, TypeScript 5, Tailwind CSS 3.4.1, Firebase 12, Lucide React | Pending confirmation | Project technical summary |
| **TSK (The Simple Krew)** | Next.js 16, React 19, TypeScript 5, Tailwind CSS 4, Express 5, MongoDB, AWS S3 & MediaConvert, FFmpeg | Vercel (`tsk-alpha.vercel.app` / `thesimplekrew.com`), Dedicated Node.js host (`tskapi.t4gverse.com`) | Project technical summary |
| **SellingBot V1** | Go (monolith, `whatsmeow`), PostgreSQL, SQLite, Embedded admin UI, Docker | Railway (IaC TypeScript, Volume) | Project technical summary |
| **Jananayagam** | React, Vite, JavaScript, ESLint, Oxc/SWC | Pending confirmation | Project technical summary |
| **kaleeswari** | TypeScript, JavaScript, HTML | Pending confirmation | Owner tech stack note |
| **tagverseiio-png/lentoneweb** | TypeScript, Next.js, npm, ESLint | Pending confirmation | GitHub Tech Stack snapshot |
| **tagverseiio-png/elephant_production** | JavaScript, Next.js, npm, ESLint, Claude Code (`AGENTS.md`) | Pending confirmation | GitHub Tech Stack snapshot |
| **tagverseiio-png/tagverse_web** | TypeScript, Next.js, Tailwind CSS, npm, Claude Code | Pending confirmation | GitHub Tech Stack snapshot |
| **tagverseiio-png/Tagverse_crm** | TypeScript, Next.js, Tailwind CSS, PostCSS, Docker, npm, ESLint, Claude Code (`AGENTS.md`) | Pending confirmation | GitHub Tech Stack snapshot |
| **tagverseiio-png/crm_landing_page** | TypeScript, Next.js, Tailwind CSS, npm | Pending confirmation | GitHub Tech Stack snapshot |
| **tagverseiio-png/abroadly.edu** | JavaScript, Vite, Tailwind CSS, npm, ESLint | Vercel | GitHub Tech Stack snapshot |
| **tagverseiio-png/Blizzen-Creations-Anna-nager** | TypeScript, Vite, Tailwind CSS, PostCSS, npm, ESLint | Vercel | GitHub Tech Stack snapshot |
| **tagverseiio-png/adroid** | JavaScript, Vite, PostCSS, npm, ESLint | Vercel | GitHub Tech Stack snapshot |
| **Sanjievkumar/p-mac** | JavaScript, Vite, Tailwind CSS, PostCSS, npm, ESLint | Vercel | GitHub Tech Stack snapshot |
| **tagverseiio-png/timber_website** | TypeScript, Next.js, npm, ESLint, GitHub Actions, Claude Code (`AGENTS.md`) | Pending confirmation | GitHub Tech Stack snapshot |
| **tagverseiio-png/goa_night_life** | TypeScript, npm, Docker, Turborepo, VS Code | Pending confirmation | GitHub Tech Stack snapshot |
| **tagverseiio-png/elephant_media** | JavaScript, Next.js, npm, ESLint, Claude Code (`AGENTS.md`) | Pending confirmation | GitHub Tech Stack snapshot |
| **tagverseiio-png/Elephant-productions** | JavaScript, npm | Pending confirmation | GitHub Tech Stack snapshot |
| **tagverseiio-png/tagverse_website** | TypeScript, Next.js, Tailwind CSS, PostCSS, npm, ESLint | Netlify | GitHub Tech Stack snapshot |

---

## 1. Soora

**Source:** Repository technical records (`package.json`, `backend/package.json`, `netlify.toml`, `backend/.env.example`, `.env.local.example`, `components.json`)

| Layer | Technologies | Notes / Source Record |
| :--- | :--- | :--- |
| **Frontend** | Next.js (App Router `13.5.1`), React / React DOM (`18.2.0`), TypeScript (`5.2.2`), Tailwind CSS (`3.3.3`), Radix UI (`@radix-ui/react-*`), `tailwindcss-animate`, `lucide-react`, `react-hook-form` (`^7.53.0`), `zod` (`^3.23.8`), `@hookform/resolvers` (`^3.9.0`) | `package.json`, `components.json` |
| **Backend** | Node.js (`>=26.0.0`), TypeScript (`5.3.3`), Express.js (`^4.18.2`), `cors`, `compression`, `express-rate-limit`, `express-validator` | `backend/package.json` |
| **Database & Storage** | Firebase Realtime Database (`firebase` client SDK `^13.4.0`), Redis (`ioredis` `^5.3.2`) | Application data persistence; caching and session storage (`package.json`, `backend/package.json`, `backend/.env.example`) |
| **Authentication & Security** | JSON Web Tokens (`jsonwebtoken` `^9.0.2`) | `backend/package.json`, `backend/.env.example` |
| **Integrations & Services** | Stripe (`stripe` `^14.9.0`, `SGD`), Lalamove REST API (`LALAMOVE_BASE_URL`, `SG`), `nodemailer` (`^6.9.7`) & Company Mail Service (`MAIL_SERVICE_URL`, `noreply@soora.sg`), Unsplash (`unsplash-js` `^7.0.0`) | `package.json`, `backend/package.json`, `backend/.env.example`, `.env.local.example` |
| **Hosting & Deployment** | Netlify (`@netlify/plugin-nextjs` `^5.15.1`, `NODE_VERSION = "26"`, `npx next build`) | `netlify.toml`, `package.json` |
| **Tooling & Quality** | ESLint (`8.49.0`, `eslint-config-next` `13.5.1`), `tsc --noEmit`, `nodemon` (`^3.0.2`), `ts-node` (`^10.9.2`), smoke test script (`scripts/smoke-test.js`) | `package.json`, `backend/package.json` |

---

## 2. tsk-crm (White-Labelled CRM)

**Source:** Repository technical records

| Layer | Technologies | Notes / Source Record |
| :--- | :--- | :--- |
| **Frontend** | Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS 3, shadcn/ui, `next-themes`, `@hello-pangea/dnd`, Recharts, jsPDF, Firebase client SDK (Auth & RTDB), Zod | `crm-frontend` |
| **Backend** | Next.js 15 Route Handlers (API only), TypeScript, `firebase-admin`, `googleapis`, Nodemailer (Gmail SMTP), Zod | `crm-backend` |
| **Database & Storage** | Firebase Realtime Database (org-scoped under `/orgs/{orgId}`), `database.rules.json` | Firebase security rules |
| **Authentication & Security** | Firebase Authentication (Google & Email/Password), Firebase ID token verification (Bearer token), Google OAuth 2.0, AES-256-GCM (refresh token encryption), HMAC-signed OAuth state, CORS restricted to frontend origin | — |
| **Integrations & Services** | Google Calendar API, Gmail SMTP (notifications & daily digest), MCP server (Streamable HTTP, JSON-RPC 2.0, protocol `2025-06-18`), MCP OAuth (RFC 8414 discovery, auth code with refresh token rotation), Social integrations (Facebook/Instagram, LinkedIn, X, YouTube: stubbed) | — |
| **Hosting & Deployment** | Vercel (Hobby tier: `crm-frontend` & `crm-backend`), Vercel Cron (daily: `/api/automations/overdue`, `/api/automations/digest`), Firebase CLI | Production frontend: `https://crm.thesimplekrew.com` |
| **Tooling & Quality** | Node.js, npm, Git, `tsx` (test runner and seed scripts) | — |

---

## 3. JanaNayagam CM Macro-Governance Dashboard

**Source:** Project technical summary

| Layer | Technologies | Notes / Source Record |
| :--- | :--- | :--- |
| **Frontend** | React, Tailwind CSS, `lucide-react`, `framer-motion` | — |
| **Backend** | Pending confirmation | — |
| **Database & Storage** | Pending confirmation | — |
| **Authentication & Security** | Pending confirmation | — |
| **Integrations & Services** | Pending confirmation | — |
| **Hosting & Deployment** | Pending confirmation | — |
| **Tooling & Quality** | Pending confirmation | — |

---

## 4. Lovable Project *(Name Not Specified in README)*

**Source:** Project README *(official project name: Pending confirmation)*

| Layer | Technologies | Notes / Source Record |
| :--- | :--- | :--- |
| **Frontend** | Vite, TypeScript, React, shadcn-ui, Tailwind CSS | — |
| **Backend** | Pending confirmation | — |
| **Database & Storage** | Pending confirmation | — |
| **Authentication & Security** | Pending confirmation | — |
| **Integrations & Services** | Pending confirmation | — |
| **Hosting & Deployment** | Lovable (Share -> Publish), GitHub | — |
| **Tooling & Quality** | Node.js, npm | — |

---

## 5. cityprodriver

**Source:** Project README

| Layer | Technologies | Notes / Source Record |
| :--- | :--- | :--- |
| **Frontend** | Vite, TypeScript, React, shadcn-ui, Tailwind CSS | — |
| **Backend** | Pending confirmation | — |
| **Database & Storage** | Pending confirmation | — |
| **Authentication & Security** | Pending confirmation | — |
| **Integrations & Services** | Pending confirmation | — |
| **Hosting & Deployment** | Lovable, GitHub | — |
| **Tooling & Quality** | Node.js, npm, Git | — |

---

## 6. Village Owner

**Source:** Owner tech stack note

| Layer | Technologies | Notes / Source Record |
| :--- | :--- | :--- |
| **Frontend** | HTML | — |
| **Backend** | Pending confirmation | — |
| **Database & Storage** | Pending confirmation | — |
| **Authentication & Security** | Pending confirmation | — |
| **Integrations & Services** | Pending confirmation | — |
| **Hosting & Deployment** | Pending confirmation | — |
| **Tooling & Quality** | Pending confirmation | — |

---

## 7. havefun

**Source:** Project technical summary

| Layer | Technologies | Notes / Source Record |
| :--- | :--- | :--- |
| **Frontend** | Vite, TypeScript, React, shadcn-ui, Tailwind CSS | — |
| **Backend** | Pending confirmation | — |
| **Database & Storage** | Pending confirmation | — |
| **Authentication & Security** | Pending confirmation | — |
| **Integrations & Services** | Pending confirmation | — |
| **Hosting & Deployment** | Lovable, GitHub | — |
| **Tooling & Quality** | Node.js, npm, Git | — |

---

## 8. mix_masters

**Source:** Project technical summary

| Layer | Technologies | Notes / Source Record |
| :--- | :--- | :--- |
| **Frontend** | React, Vite, JavaScript | — |
| **Backend** | Pending confirmation | — |
| **Database & Storage** | Pending confirmation | — |
| **Authentication & Security** | Pending confirmation | — |
| **Integrations & Services** | Pending confirmation | — |
| **Hosting & Deployment** | Pending confirmation | — |
| **Tooling & Quality** | Node.js, npm, ESLint, Babel (`@vitejs/plugin-react`) or SWC (`@vitejs/plugin-react-swc`) for Fast Refresh | — |

---

## 9. Lentone CRM

**Source:** Project technical summary

| Layer | Technologies | Notes / Source Record |
| :--- | :--- | :--- |
| **Frontend** | Next.js (App Router), React, TypeScript, shadcn/ui, SWR (polling-based realtime), Firebase client SDK (Auth & RTDB), Zod | `crm-frontend` |
| **Backend** | Next.js Route Handlers (`/api/app/events`, `/api/app/tasks`), `firebase-admin` | Webhook and app API |
| **Database & Storage** | Firebase Realtime Database, `database.rules.json` | Firebase security rules |
| **Authentication & Security** | Firebase Authentication (Google & Email/Password), Bearer token authentication (`APP_API_KEY`) | — |
| **Integrations & Services** | Expo app (HTTPS webhook and polling API) | Mobile app integration |
| **Hosting & Deployment** | Vercel, Firebase CLI (database rules deployment) | — |
| **Tooling & Quality** | Node.js, npm, Git, ESLint | — |

---

## 10. EVM CENEMAS

**Source:** Project technical summary

| Layer | Technologies | Notes / Source Record |
| :--- | :--- | :--- |
| **Frontend** | Next.js, React, Geist (via `next/font`) | — |
| **Backend** | Pending confirmation | — |
| **Database & Storage** | Pending confirmation | — |
| **Authentication & Security** | Pending confirmation | — |
| **Integrations & Services** | Pending confirmation | — |
| **Hosting & Deployment** | Vercel | — |
| **Tooling & Quality** | `create-next-app`, Node.js, npm | — |

---

## 11. TSK CRM

**Source:** Project technical summary

| Layer | Technologies | Notes / Source Record |
| :--- | :--- | :--- |
| **Frontend** | Next.js, React, Geist (via `next/font`) | — |
| **Backend** | Pending confirmation | — |
| **Database & Storage** | Pending confirmation | — |
| **Authentication & Security** | Pending confirmation | — |
| **Integrations & Services** | Pending confirmation | — |
| **Hosting & Deployment** | Vercel | — |
| **Tooling & Quality** | `create-next-app`, Node.js, npm | — |

---

## 12. elephant_production_global

**Source:** Project technical summary

| Layer | Technologies | Notes / Source Record |
| :--- | :--- | :--- |
| **Frontend** | Next.js 13 (App Router), React 18, TypeScript, Tailwind CSS 3, Radix UI, Framer Motion, React Hook Form, Zod, Lucide React | — |
| **Backend** | Pending confirmation | — |
| **Database & Storage** | Pending confirmation | — |
| **Authentication & Security** | Pending confirmation | — |
| **Integrations & Services** | Pictime (photo galleries) | — |
| **Hosting & Deployment** | Netlify | — |
| **Tooling & Quality** | Node.js, npm, ESLint, PostCSS | — |

---

## 13. crm-landing-page

**Source:** Project technical summary

| Layer | Technologies | Notes / Source Record |
| :--- | :--- | :--- |
| **Frontend** | Next.js 14 (App Router), React 18, TypeScript 5, Tailwind CSS 3 (`3.4.1`), Lucide React, Google Fonts (`next/font/google` — Plus Jakarta Sans) | — |
| **Backend** | Next.js Route Handlers (`src/app/api/patch/route.ts`) | — |
| **Database & Storage** | Firebase 12 (Realtime Database) | — |
| **Authentication & Security** | Firebase 12 (Authentication) | — |
| **Integrations & Services** | — | — |
| **Hosting & Deployment** | Pending confirmation | — |
| **Tooling & Quality** | Node.js, npm, ESLint (`eslint` + `eslint-config-next`), PostCSS, `tsx` & `dotenv` (database seeding via `scripts/seed.ts`) | — |

---

## 14. TSK (The Simple Krew)

**Source:** Project technical summary

| Layer | Technologies | Notes / Source Record |
| :--- | :--- | :--- |
| **Frontend** | Next.js 16 (App Router, React Compiler), React 19, TypeScript 5, Tailwind CSS 4, Framer Motion, Lenis (smooth scrolling), HLS.js (HLS video streaming), Lucide React, `clsx`, `tailwind-merge` | — |
| **Backend** | Express 5 (clustered Node.js API + dedicated video worker), Multer (file uploads), Helmet, CORS, Compression, `express-rate-limit` | — |
| **Database & Storage** | MongoDB (official Node.js driver), AWS S3 (media storage & presigned direct uploads) | — |
| **Authentication & Security** | JWT (`jsonwebtoken`), `bcryptjs` | — |
| **Integrations & Services** | AWS Elemental MediaConvert (cloud video transcoding), FFmpeg (`fluent-ffmpeg` & `@ffmpeg-installer/ffmpeg` for local video processing) | Media pipeline |
| **Hosting & Deployment** | Vercel (frontend: `tsk-alpha.vercel.app` / `thesimplekrew.com`), Dedicated Node.js/Express API host (`tskapi.t4gverse.com`) | — |
| **Tooling & Quality** | Node.js, npm, ESLint 9 (`eslint-config-next`), PostCSS (`@tailwindcss/postcss`), TypeScript (`ts-node`, `tsx`), Concurrently, `dotenv` | — |

---

## 15. SellingBot V1

**Source:** Project technical summary

| Layer | Technologies | Notes / Source Record |
| :--- | :--- | :--- |
| **Frontend** | Embedded admin UI | — |
| **Backend** | Go (monolith: REST API, WhatsApp worker, follow-up scheduler) | — |
| **Database & Storage** | PostgreSQL, SQLite (WhatsApp session file), Railway volume (image storage) | — |
| **Authentication & Security** | JWT authentication | — |
| **Integrations & Services** | `whatsmeow` (WhatsApp integration) | — |
| **Hosting & Deployment** | Railway, Docker, Railway IaC (TypeScript) | — |
| **Tooling & Quality** | Node.js, npm, `pg_dump` (backups) | — |

---

## 16. Jananayagam

**Source:** Project technical summary

| Layer | Technologies | Notes / Source Record |
| :--- | :--- | :--- |
| **Frontend** | React, Vite, JavaScript | — |
| **Backend** | Pending confirmation | — |
| **Database & Storage** | Pending confirmation | — |
| **Authentication & Security** | Pending confirmation | — |
| **Integrations & Services** | Pending confirmation | — |
| **Hosting & Deployment** | Pending confirmation | — |
| **Tooling & Quality** | Node.js, npm, ESLint, Oxc (`@vitejs/plugin-react`) or SWC (`@vitejs/plugin-react-swc`) for Fast Refresh | — |

---

## 17. kaleeswari

**Source:** Owner tech stack note

| Layer | Technologies | Notes / Source Record |
| :--- | :--- | :--- |
| **Frontend** | TypeScript, JavaScript, HTML | — |
| **Backend** | Pending confirmation | — |
| **Database & Storage** | Pending confirmation | — |
| **Authentication & Security** | Pending confirmation | — |
| **Integrations & Services** | Pending confirmation | — |
| **Hosting & Deployment** | Pending confirmation | — |
| **Tooling & Quality** | Pending confirmation | — |

---

## 18. GitHub Repositories

Sourced from GitHub repository Tech Stack snapshots.

| Repository | Languages & Frameworks | Styling & Build | Hosting & CI/CD | Tooling & Docs |
| :--- | :--- | :--- | :--- | :--- |
| `tagverseiio-png/lentoneweb` | TypeScript, Next.js | — | Pending confirmation | npm, ESLint, `README` |
| `tagverseiio-png/elephant_production` | JavaScript, Next.js | — | Pending confirmation | npm, ESLint, Claude Code, `AGENTS.md`, `README` |
| `tagverseiio-png/tagverse_web` | TypeScript, Next.js | Tailwind CSS | Pending confirmation | npm, Claude Code |
| `tagverseiio-png/Tagverse_crm` | TypeScript, Next.js | Tailwind CSS, PostCSS | Docker | npm, ESLint, Claude Code, `AGENTS.md`, `README` |
| `tagverseiio-png/crm_landing_page` | TypeScript, Next.js | Tailwind CSS | Pending confirmation | npm |
| `tagverseiio-png/abroadly.edu` | JavaScript | Tailwind CSS, Vite | Vercel | npm, ESLint, `README` |
| `tagverseiio-png/Blizzen-Creations-Anna-nager` | TypeScript | Tailwind CSS, PostCSS, Vite | Vercel | npm, ESLint |
| `tagverseiio-png/adroid` | JavaScript | PostCSS, Vite | Vercel | npm, ESLint, `README` |
| `Sanjievkumar/p-mac` | JavaScript | Tailwind CSS, PostCSS, Vite | Vercel | npm, ESLint, `README` |
| `tagverseiio-png/timber_website` | TypeScript, Next.js | — | GitHub Actions | npm, ESLint, Claude Code, `AGENTS.md`, `README` |
| `tagverseiio-png/goa_night_life` | TypeScript | — | Docker | npm, Turborepo, VS Code |
| `tagverseiio-png/elephant_media` | JavaScript, Next.js | — | Pending confirmation | npm, ESLint, Claude Code, `AGENTS.md` |
| `tagverseiio-png/Elephant-productions` | JavaScript | — | Pending confirmation | npm, `README` |
| `tagverseiio-png/tagverse_website` | TypeScript, Next.js | Tailwind CSS, PostCSS | Netlify | npm, ESLint, `README` |
