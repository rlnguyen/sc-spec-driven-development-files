# Requirements: Phase 1 Foundation

## Scope

Roadmap Phase 1, all three items:

1. Scaffold Next.js (App Router) with TypeScript (strict), Tailwind, ESLint, Prettier.
2. Landing page showing the name "AgentClinic" and the tagline "Relief for overworked agents".
3. Vitest and Playwright, each with one passing smoke test.

## Out of scope

Navigation, dashboard, database, Prisma, Zod usage, any domain models (Phases 2+). Visual polish beyond a clean, readable landing page (Phase 8).

## Decisions

- **Folder rename:** `spec/` renamed to `specs/`; feature work lives in `specs/YYYY-MM-DD-feature-name/`.
- **Replace the placeholder setup:** remove `src/index.ts` and the `tsc` build script; Next.js becomes the build and runtime.
- **Tagline:** "Relief for overworked agents" (from the mission).
- **Stack** follows `specs/tech-stack.md`: Next.js, React, Tailwind, Vitest, Playwright, ESLint, Prettier, Node.js LTS.
- **Strict TypeScript**; no `any` without a comment.
- **Smoke tests:** Vitest checks the landing page renders name and tagline; Playwright loads `/` in a browser and checks the same.

## Context

- Mission: playful satire on top of a reliable system; the dashboard is the front door (later phases).
- Repo currently holds only a bare TypeScript project (`package.json`, `tsconfig.json`, `src/index.ts`) plus specs.
- Branch: `phase-1-foundation`.
