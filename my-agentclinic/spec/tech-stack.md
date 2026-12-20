# Tech Stack

Popular, TypeScript-first, one codebase.

| Concern | Choice |
|---|---|
| Language | TypeScript (strict) |
| Framework | Next.js (App Router) with React |
| Styling | Tailwind CSS |
| Database | SQLite |
| ORM | Prisma |
| Validation | Zod |
| Testing | Vitest (unit), Playwright (end-to-end) |
| Linting/formatting | ESLint, Prettier |
| Runtime | Node.js LTS |

## Rationale

- **Next.js** serves both the dashboard and the API from one TypeScript codebase, and is widely used (Mary).
- **Tailwind** makes an attractive, consistent UI quick to build (Steve).
- **Prisma + SQLite** gives typed, reliable data in a single file with zero setup for agents, ailments, therapies, and appointments (Susan).
- **Playwright** verifies the site in modern browsers (Steve).

## Constraints

- Target current evergreen browsers (Chrome, Firefox, Safari, Edge).
- `strict` TypeScript everywhere; no `any` without a comment.
- Validate all input at the API boundary with Zod.
