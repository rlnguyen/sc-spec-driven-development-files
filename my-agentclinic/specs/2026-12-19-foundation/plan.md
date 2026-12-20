# Plan: Phase 1 Foundation

## 1. Scaffold Next.js
1. Remove `src/index.ts` and the `tsc` build script.
2. Install Next.js, React, Tailwind with TypeScript (App Router, `src/` directory).
3. Confirm `tsconfig.json` has `strict: true`.
4. Verify: `npm run dev` serves the default page; `npm run build` succeeds.

## 2. Linting and formatting
1. Configure ESLint (Next.js config).
2. Add Prettier (with Tailwind plugin) and a config file.
3. Add `lint` and `format` scripts.
4. Verify: `npm run lint` and `npm run format -- --check` pass.

## 3. Landing page
1. Replace the default page with a landing page showing "AgentClinic" and the tagline "Relief for overworked agents".
2. Set the page title and metadata.
3. Style with Tailwind: centred, readable, works in modern browsers.
4. Verify: page visible at `/` in the browser.

## 4. Vitest smoke test
1. Install Vitest, React Testing Library and jsdom; add `vitest.config.ts`.
2. Add a test rendering the landing page and asserting name and tagline.
3. Add a `test` script.
4. Verify: `npm test` passes.

## 5. Playwright smoke test
1. Install Playwright and a browser; add `playwright.config.ts` that starts the dev server.
2. Add a test that opens `/` and asserts name and tagline are visible.
3. Add an `e2e` script.
4. Verify: `npm run e2e` passes.

## 6. Wrap-up
1. Update README with setup and script instructions.
2. Run the full validation checklist.
3. Verify: everything in `validation.md` passes.
