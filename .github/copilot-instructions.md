# [PROJECT NAME]: Copilot instructions

[One or two sentences: what the app does and for whom.]

## Read first
- `PRD.md` for what we are building and why. Do not add features that are not in it. New ideas go in a GitHub issue labeled `idea`.
- `DESIGN.md` for colors, type, spacing and components. Match it.
- `PROGRESS.md` and `HANDOFF.md` for where the work stands.

## Stack
- [Framework and language, for example: Next.js (App Router) + TypeScript]
- Postgres everywhere (local, Codespaces, cloud) through [ORM, for example: Drizzle or Prisma]. Migrations only.
- [Styling approach]
- [Test framework, for example: Vitest]
- Auth: [provider, for example: Clerk]. Never build your own.

## Rules
- One issue per branch. Reference the issue number in every commit message.
- Keep changes scoped to the issue you were given. Show a plan before editing more than three files.
- Never hardcode secrets. Read them from environment variables and document new ones in `.env.example`.
- Every schema change goes through a migration.
- Validate every user input on the server.
- Write at least one test for every feature we demo. Run the tests before you say you are done.
- Accessibility: semantic HTML, labels on every input, visible focus.

## After every task
1. Update `PROGRESS.md`.
2. Update `README.md` if features, setup steps or environment variables changed.
3. If the session is ending or switching machines, update `HANDOFF.md`.
