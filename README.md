# Hackathon Starter: the Prompt to Product harness

Fork this before your hackathon. It gives your team and GitHub Copilot the same rails from minute one: what you are building, how you build it, and where you left off.

> From _Prompt to Product: Hackathon Prep Edition_. See the finished example: **RouteMate**.

## Use it
1. Click **Use this template** > **Create a new repository**.
2. Open it in **Code > Codespaces > Create codespace** (Postgres is already running inside).
3. Fill in the files below, in this order, in your first 30 minutes.

| File | Fill it in when | What goes in it |
|---|---|---|
| `PRD.md` | Minute 0 to 20 | Problem, users, Must/Should/Later, user stories with acceptance criteria |
| Issues | Minute 20 to 25 | One issue per user story. Ideas go in issues labeled `idea` |
| `DESIGN.md` | Minute 25 to 30 | Export it from Google Stitch, or describe your colors and components |
| `.github/copilot-instructions.md` | Minute 30 | Your stack and rules. Copilot reads it on every request |
| `PROGRESS.md` | Every hour | Done, in progress, blocked |
| `HANDOFF.md` | Every time you switch person, machine or session | Current state, next three steps, gotchas |

## Pick your playbook
See `docs/PLAYBOOKS.md` for 4-hour, 24-hour and 48-hour-plus game plans.

## Build toward enterprise from day one
See `docs/ENTERPRISE-READY.md`. You will not do all of it at a hackathon. Pick tools that do not block any of it.

## Stretch your Copilot credits
See `docs/CREDITS.md`.

## What is already here
- Dev container with Node 22 and Postgres 16 (`DATABASE_URL` is set for you)
- Issue templates: feature (user story), idea (parking lot), bug
- CI that installs, tests and builds on every pull request
- Dependabot for dependency updates
- `.gitignore` that keeps `.env` out of git from the first commit
