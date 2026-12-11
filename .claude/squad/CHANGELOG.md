# Squad changelog

Bump `.claude/squad/VERSION` and add an entry here for every change. App repos see this in their "Sync squad" pull request.

## 1.0.0 (2026-12-11)
- First template release.
- Nine roles: researcher, product-manager, architect, ux-designer, backend, frontend, devops, qa, security-reviewer. The main session acts as the orchestrator.
- `/build` pipeline: research → brief → architecture (human approval) → UX → infrastructure → slices (build → QA → security → PR and preview).
- Product skills copied into `.claude/skills/` from anthropics/knowledge-work-plugins (Apache 2.0).
- MCP servers: Context7, GitHub, Atlassian, Figma, Postgres, Playwright, Chrome DevTools, Sentry, Vercel.
- Weekly squad sync workflow for app repos.
