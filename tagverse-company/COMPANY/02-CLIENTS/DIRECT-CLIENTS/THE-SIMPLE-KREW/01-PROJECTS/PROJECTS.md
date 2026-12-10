# Projects: THE-SIMPLE-KREW

**Status:** Working draft consolidated from `CLIENT-REGISTER.md`, `07-FINANCE`, and `05-TECHNOLOGY/TECH-STACK-INVENTORY.md`.

| Project / Engagement | Type | Current Status & Known Details | Verification |
|---|---|---|---|
| The Simple Krew Website (`Simple Crew` / `TSK Web`) | Website | Website completed; website corrections pending (`CLIENT-REGISTER.md`); ₹21,000 fully paid | Corrections pending |
| TSK White-Labelled CRM (`tsk-crm`) | CRM SaaS Platform | CRM believed completed, testing required (`CLIENT-REGISTER.md`); deployed at `https://crm.thesimplekrew.com`; ₹12,000 pending | Pending testing |

## Known Technical & Infrastructure Details (`05-TECHNOLOGY`)
- **Production URL:** `https://crm.thesimplekrew.com`
- **Frontend (`crm-frontend`):** Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS 3, `shadcn/ui`, `next-themes`, `@hello-pangea/dnd`, Recharts, jsPDF, Firebase client SDK, Zod
- **Backend (`crm-backend`):** Next.js 15 Route Handlers, TypeScript, `firebase-admin`, `googleapis`, Nodemailer (Gmail SMTP), Zod, `tsx`
- **Database & Security:** Firebase Realtime Database (`/orgs/{orgId}`, `database.rules.json`), Firebase Auth (Google & Email/Password), Google OAuth 2.0, AES-256-GCM, HMAC-signed OAuth state
- **Integrations & Hosting:** Google Calendar API, Gmail SMTP, MCP server (`2025-06-18` + RFC 8414 OAuth), Vercel (Hobby tier + Cron `/api/automations/overdue`, `/api/automations/digest`), Firebase CLI; social integrations stubbed
