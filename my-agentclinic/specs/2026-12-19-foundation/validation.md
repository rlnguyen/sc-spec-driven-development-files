# Validation: Phase 1 Foundation

The work can be merged when every item below is true.

## Automated (all must exit 0)

- [ ] `npm run build` succeeds.
- [ ] `npm run lint` reports no errors.
- [ ] `npm run format -- --check` reports no differences.
- [ ] `npx tsc --noEmit` passes with `strict` enabled.
- [ ] `npm test` (Vitest) passes: 1 smoke test.
- [ ] `npm run e2e` (Playwright) passes: 1 smoke test.

## Manual

- [ ] `npm run dev` starts, and `/` shows "AgentClinic" and "Relief for overworked agents".
- [ ] Page renders correctly in current Chrome and one other evergreen browser.
- [ ] Tailwind styles are visibly applied.

## Repo hygiene

- [ ] `specs/` contains roadmap, mission, tech-stack and this feature directory; no `spec/` remains.
- [ ] `src/index.ts` and the old `tsc` build script are gone.
- [ ] README explains how to install, run, lint, format and test.
- [ ] No unrelated changes in the diff.
