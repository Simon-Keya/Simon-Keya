# Simon Keya — Software Engineering Portfolio

This is the source code for my current personal portfolio: [simon-keya.vercel.app](https://simon-keya.vercel.app/).

The portfolio presents selected software engineering work, technical interests and project case studies. Its direction is **Editorial Engineering with elements of Modern Technology**, using a balanced black, white and deep-blue visual identity.

## Positioning

**Software Engineer | Building Scalable Digital Products**

I focus on full-stack product engineering, backend systems, SaaS architecture, data integrity and AI-enabled applications. My project work spans Go, TypeScript, JavaScript and Python, with web, API and mobile-connected product experience.

## Technology

- **Frontend:** Next.js App Router, React, TypeScript, Tailwind CSS
- **Backend:** Go, NestJS, Python, Django, FastAPI
- **Data:** PostgreSQL, Prisma, SQL
- **Mobile:** React Native / Expo
- **AI integrations:** OpenAI and Gemini APIs, model-powered application workflows
- **Engineering:** Docker, GitHub Actions, API design, testing and CI/CD

The technology list describes tools used across my work; it does not imply that every listed capability is equally mature or production-certified.

## Featured project themes

The portfolio prioritises case studies that demonstrate meaningful engineering decisions rather than simply listing every repository:

- Multi-tenant business software and SaaS architecture
- Learning and education platforms
- Restaurant operations, inventory and POS workflows
- Python/Django backend and data-oriented work
- Corporate and client-facing digital products

Project case studies should clearly state the implemented scope, my contribution, the technologies used and any outstanding validation. Do not invent customer counts, performance metrics, testimonials, integrations or deployment claims.

## Local development

Requirements: Node.js and npm.

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Verification

Run the checks supported by the package scripts:

```bash
npm run build
npm run lint
npx tsc --noEmit
```

A successful command should be recorded against the exact commit and environment where it was executed. Do not describe a syntax-only transpilation as a full TypeScript typecheck.

## Project structure

- `app/page.tsx` — homepage and selected project experience
- `app/projects/[slug]/page.tsx` — project case-study pages
- `app/globals.css` — global styles and design system
- `app/layout.tsx` — root layout and metadata
- `public/` — imagery, brand assets and résumé
- `docs/` — supporting portfolio documentation

## Content and accuracy

- Distinguish completed implementation from work in progress.
- Describe RestFlow's Go migration as staged work; do not imply the migration or release is complete.
- Do not describe Accommodation Guru as a booking engine.
- Keep the Inari Kicchin website's view-only menu scope separate from restaurant operations software.
- Treat payment-provider, deployment and production-readiness claims as verified only when supported by execution evidence.

## Contact

Visit [simon-keya.vercel.app](https://simon-keya.vercel.app/) for the latest portfolio and contact information.
