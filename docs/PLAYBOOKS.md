# Hackathon playbooks: the clock is your spec

The harness is the same at every length. The scope is what changes.

| | 4 hours | 24 hours | 48 hours or more |
|---|---|---|---|
| **Requirements** | One-page PRD, 3 issues | PRD, user stories, full issue backlog | Add a roadmap and `later` issues |
| **Mockup** | Describe screens straight to Copilot | Google Stitch, export DESIGN.md | Stitch design system |
| **Runs where** | Locally or a Codespaces port | GitHub Pages, Vercel, Azure or Heroku | Containers (Dockerfile) with CI/CD |
| **Data** | JSON file or Postgres in Codespaces | Postgres: Codespaces, then a free cloud tier | Managed Postgres, auth, backups |
| **Agents** | VS Code agent mode only | Plus the cloud agent on well-written issues | Parallel sessions in the Copilot app |

## 4 hours
- Minute 0 to 20: PRD and 3 issues. Cut everything that is not the demo.
- Build in one Codespace. Commit every 30 minutes.
- Last 30 minutes: freeze features, write the README, rehearse the demo.

## 24 hours
- First hour: PRD, issues, DESIGN.md, instructions. This hour pays for itself.
- Split work by issue, one branch each. Use the cloud agent for one well-defined issue overnight.
- Deploy by hour 12 so the last hours are polish, not panic.
- Update HANDOFF.md every time someone sleeps.

## 48 hours or more
- Same as 24 hours, plus: auth, a real cloud database, error tracking, and a staging deploy.
- Run agents in parallel from the Copilot app, one issue each.
- Reserve the last 4 hours for testing, the pitch and a backup demo video.
