# Enterprise-ready: what real companies check, and the hackathon move that does not block it

**Rule:** the same tech from laptop to cloud. Upgrade the size, not the stack.

| Area | Enterprise standard | Hackathon move that does not block it |
|---|---|---|
| Database | Managed Postgres, replicas, point-in-time recovery | Postgres in Codespaces, then Supabase or Neon, then Azure Database for PostgreSQL. Same SQL the whole way |
| Schema | Versioned migrations, reviewed like code | An ORM with migrations (Drizzle or Prisma) from minute one |
| Auth | SSO (OIDC) with Entra ID or Okta, roles, MFA | Never roll your own. Clerk or Supabase Auth, which are standards-based |
| Secrets | A vault (Key Vault, Doppler), rotation | `.env` in `.gitignore` from the first commit. Turn on secret scanning |
| Security | Dependency and code scanning, least privilege, input validation | Dependabot and code scanning on. Validate every input on the server |
| Hosting | Containers, autoscale, staging and production | A Dockerfile on day one |
| Scalability | Stateless services, caching, queues | Keep state in the database, not server memory. Config in environment variables |
| Backups | Automated backups, tested restores, recovery targets | A seed script that rebuilds your data from scratch |
| Observability | Logs, metrics, alerts, error tracking | Sentry (free in the Student Pack) in five minutes |
| CI/CD | Every merge tested and deployed | One GitHub Actions workflow: install, test, build |
| Testing | Unit, integration, end to end | One test for the feature you demo |
| Privacy | Compliance (for example Jamaica's Data Protection Act, GDPR), retention, consent | Collect only what you need. No real personal data in the demo |
| Accessibility | WCAG compliance | Semantic HTML, contrast, labels, alt text |
| Docs | Architecture docs, runbooks, onboarding | README that updates itself, PRD.md, HANDOFF.md |
