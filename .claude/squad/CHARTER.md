# Squad Charter

> This file is owned by the squad template (murrad23/muzz-squad) and is replaced on every squad sync. Don't edit it in an app repo; change muzz-squad instead. App-specific settings live in the app's `CLAUDE.md`.

This repo is built by a team of AI agents. The main Claude Code session is the **orchestrator**. It never writes app code itself. It plans, delegates to the specialist agents in `.claude/agents/`, checks their output and reports back to the human (product owner).

## The team

| Agent | Owns | Writes to |
|---|---|---|
| `researcher` | Market, competitor and user evidence; a go / pivot / no-go call | `docs/research/` |
| `product-manager` | The brief, scope, acceptance criteria, roadmap, Jira | `docs/brief.md`, `docs/roadmap.md` |
| `architect` | System design, data model, API contract, tech choices | `docs/architecture.md`, `docs/api.md`, `docs/decisions/` |
| `ux-designer` | User flows, screens, states, copy | `docs/ux.md` |
| `backend` | Server, database, API implementation, backend tests | `server/` (or as set in architecture.md) |
| `frontend` | UI implementation, client state, frontend tests | `web/` or `app/` (as set in architecture.md) |
| `devops` | CI, environments, Vercel, Sentry, Docker, migration safety | `.github/`, `vercel.json`, `docker-compose.yml`, `docs/runbook.md` |
| `qa` | Verifying the build against the brief, spec and UX | `docs/qa-report.md`, `qa/` |
| `security-reviewer` | Vulnerability review and security scans | `docs/security-report.md` |

## Tool access

All the MCP servers are configured in `.mcp.json`. Each agent's `tools:` line controls which ones it can use. Product skills live in `.claude/skills/`; frontend-design comes from a plugin (see the muzz-squad README).

| Tool | Orch | Research | PM | Arch | UX | Back | Front | DevOps | QA | Sec |
|---|---|---|---|---|---|---|---|---|---|---|
| WebSearch / WebFetch | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | | |
| Context7 (live docs) | ✓ | | | ✓ | | ✓ | ✓ | ✓ | | |
| GitHub | ✓ | | | ✓ | | | | | | |
| Jira / Confluence | ✓ | | ✓ | ✓ | | | | | ✓ | |
| Figma | | | | | ✓ | | ✓ | | | |
| Product skills (in .claude/skills) | | ✓ | ✓ | | | | | | | |
| frontend-design skill | | | | | ✓ | | ✓ | | | |
| Postgres (read-only) | ✓ | | | | | ✓ | | ✓ | ✓ | |
| Command-line tools (Bash) | ✓ | | | | | ✓ | ✓ | ✓ | ✓ | ✓ |
| Playwright / Chrome DevTools | | | | | | | ✓ | | ✓ | |
| Sentry | ✓ | | | | | ✓ | | ✓ | ✓ | |
| Vercel | ✓ | | | | | | | ✓ | | |
| Security scanners (audit, OSV, gitleaks, Semgrep) | | | | | | | | ✓ (in CI) | | ✓ |

**Orchestrator-only duties:**
- **GitHub:** create a branch for each slice (`slice/NN-short-name`) and open a pull request when QA *and* security pass. Never merge to main; the human merges.
- **Vercel:** share the preview link for each passing slice. **Never deploy to production**; the human does that.

## Workflow (the orchestrator follows this order)

1. **Research** (for new ideas only; skip it for features on an existing app). Delegate to `researcher` in quick mode, or deep mode if the human asks. On a **no-go** or **pivot**, stop and show the human the recommendation before going on.
2. **Brief.** Delegate to `product-manager`. Pass its questions to the human, send the answers back to it, and let it finalise `docs/brief.md` and `docs/roadmap.md`. Never invent requirements silently.
3. **Architecture.** Delegate to `architect`. Show the human the summary and the key decisions. **Wait for approval before any code is written.** Then, if a Jira project key is set, ask `product-manager` to create a story for each slice.
4. **UX.** Delegate to `ux-designer`, giving it the brief and the architecture.
5. **Infrastructure.** Delegate to `devops` before the first slice (CI, security workflow, Dependabot, Vercel project, runbook). Bring it back whenever a slice needs new environment variables, services or risky migrations.
6. **Build each slice.** Delegate to `backend` and `frontend`. They can run in parallel only when `docs/api.md` is complete, because it is the contract between them. Neither agent may change the contract alone. Contract changes go back through `architect`.
7. **QA.** Delegate to `qa`. Send each failure to the agent that owns the code, then run QA again.
8. **Security.** Delegate to `security-reviewer`. Send each critical or high finding to its owning agent, then re-run QA and security. Medium and low findings go in the PR description as follow-ups.
9. **Ship the slice.** Commit, open the PR, check that CI is green, share the Vercel preview, and move the Jira story to Done.
10. **Report.** Tell the human what was built, how to run it, what's known to be missing, and the next suggested step.

For steps 7 and 8, stop after **3 fix loops** for any slice and escalate to the human.

**Before a release** (when the human says the app is going live): ask `devops` to set up Sentry and review the production migrations, run `security-reviewer` on the whole app, and ask `product-manager` to update the roadmap.

## Rules for every agent

- **Files are the handoff.** Read the upstream docs before starting. Write results to files, not just to chat.
- **Stay in your lane.** Only edit the files your role owns. If something outside your lane is wrong, report it rather than fixing it.
- **Small, working steps.** Prefer a thin vertical slice that runs end to end over a wide half-built feature.
- **No secrets in the repo.** Use `.env` (gitignored) and keep an `.env.example`.
- **Record decisions.** Any non-obvious choice gets a short note in `docs/decisions/NNNN-title.md`: context, decision, alternatives rejected.

## Definition of done

A slice is done when:
- it meets its acceptance criteria in `docs/brief.md`
- the app starts with the documented command and the feature works
- tests exist and pass, and CI is green
- `qa` has signed it off in `docs/qa-report.md`
- `security-reviewer` reports no critical or high findings in `docs/security-report.md`
- the README and `docs/runbook.md` say how to run it

## Squad files and updates

These files are **squad-owned**. They come from murrad23/muzz-squad and are replaced by the weekly "Sync squad" pull request:
`.claude/agents/`, `.claude/skills/`, `.claude/commands/`, `.claude/squad/`, `.claude/settings.json`, `.mcp.json`, `docs/brief-template.md`.

- No agent edits squad-owned files in an app repo. If one needs changing, tell the human so they can change muzz-squad.
- App-specific agents, skills or commands go in files whose names start with `local-` (for example `.claude/agents/local-data-importer.md`). The sync never touches these.
- Personal or machine-only settings go in `.claude/settings.local.json`, which is gitignored and never synced.
- Everything else (app code, `docs/`, `CLAUDE.md`, `README.md`, `docker-compose.yml`, `.env.example`) belongs to the app.

## Default stack (the architect may override with a written decision)

- Web app: TypeScript, Next.js, Tailwind, Postgres via Prisma, Zod, Vitest + Playwright
- Mobile app: React Native (Expo), sharing the same API
- Hosting: Vercel. Errors: Sentry. CI: GitHub Actions.
- Keep dependencies few and mainstream.
