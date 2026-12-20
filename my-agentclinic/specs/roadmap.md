# Roadmap

Vertical slices, in very small phases. Each phase ends with something that runs and can be checked.

## Phase 1: Foundation
1. Scaffold Next.js with TypeScript, Tailwind, ESLint, Prettier.
2. Add a landing page with the AgentClinic name and tagline.
3. Add Vitest and Playwright with one passing smoke test each.

## Phase 2: Dashboard shell
1. Add a layout with navigation (Agents, Ailments, Therapies, Appointments).
2. Add a dashboard home page with placeholder cards.

## Phase 3: Database
1. Add SQLite and Prisma, with a first migration.
2. Add a seed script with sample data.

## Phase 4: Agents
1. Define the Agent model.
2. List agents on a page.
3. Add an agent detail page.
4. Add create and edit forms for agents.

## Phase 5: Ailments
1. Define the Ailment model, linked to Agent.
2. List ailments, with a view on the agent page.
3. Add a form to record an ailment.

## Phase 6: Therapies
1. Define the Therapy model.
2. List and show therapies.
3. Link therapies to ailments they treat.

## Phase 7: Appointments
1. Define the Appointment model (agent, therapy, time).
2. List appointments on the dashboard.
3. Add a booking form.
4. Prevent double-booking.
5. Add cancel and reschedule.

## Phase 8: Polish
1. Visual design pass (type, colour, empty states).
2. Responsive layout and modern browser checks.
3. Accessibility pass.
4. End-to-end test for the booking flow.

## Phase 9: Release
1. Authentication for staff.
2. Deployment and a persistent volume for the SQLite file.
