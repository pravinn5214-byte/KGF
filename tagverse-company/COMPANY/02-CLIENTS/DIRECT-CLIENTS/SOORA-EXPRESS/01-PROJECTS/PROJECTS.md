# Projects: SOORA-EXPRESS

**Status:** Working draft consolidated from `CLIENT-REGISTER.md`, `07-FINANCE`, and `05-TECHNOLOGY/TECH-STACK-INVENTORY.md`.

| Project / Engagement | Type | Current Status & Known Details | Verification |
|---|---|---|---|
| Soora Express Web Platform (`Soora` / `Soora Web`) | E-commerce Web App + Express Backend | Website built/deployed on Netlify; ₹45,000 total / ₹30,000 received / ₹15,000 pending (conflicts with ₹35k/₹20k note) | Financial reconciliation required |

## Known Technical & Infrastructure Details (`05-TECHNOLOGY`)
- **Runtime & Languages:** Node.js `>=26.0.0`, TypeScript (`5.2.2` frontend / `5.3.3` backend)
- **Frontend:** Next.js `13.5.1` (App Router), React `18.2.0`, Tailwind CSS `3.3.3`, Radix UI, `react-hook-form`, `zod`, `unsplash-js`
- **Backend:** Express.js `^4.18.2`, JWT (`jsonwebtoken`), `cors`, `compression`, `express-rate-limit`, `express-validator`
- **Database & Cache:** Firebase Realtime Database (`^13.4.0`), Redis (`ioredis` `^5.3.2`)
- **Integrations & Hosting:** Netlify, Stripe (`SGD`), Lalamove API (`SG`), Nodemailer / Company Mail Service (`noreply@soora.sg`)
