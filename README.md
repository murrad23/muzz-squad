# Muzz Squad: AI agent team template for Claude Code

The single source of truth for David Murray's app-building squad: nine AI agents (researcher, product manager, architect, UX, backend, frontend, DevOps, QA and security reviewer) with Claude Code's main session as the orchestrator.

**Start every new app from this template, and change the squad only here.** App repos pick up changes through a weekly pull request.

## Start a new app

1. On GitHub, open this repo, then choose **Use this template → Create a new repository**. Give it a name (for example `habit-app`).
2. In the new repo, go to **Settings → Actions → General** and tick **"Allow GitHub Actions to create and approve pull requests"**. The squad sync needs this.
3. If this template repo is private, add a repo secret **`SQUAD_SYNC_TOKEN`** to the new repo: a fine-grained token with read-only Contents access to `murrad23/muzz-squad`.
4. Open the new repo in Claude Code (on the web, on your phone or on your laptop) and run:
   ```
   /build your idea in one sentence
   ```
   Add `deep:` before the idea for deep research.

Replace this README in the new app. The squad's docs live in `.claude/squad/`.

## Change the squad

1. Edit the files here, in `muzz-squad`:
   - `.claude/agents/`: the roles
   - `.claude/commands/build.md`: the pipeline
   - `.claude/skills/`: shared skills
   - `.claude/squad/CHARTER.md`: team rules, tool access, workflow and definition of done
   - `.claude/settings.json` and `.mcp.json`: tool permissions and MCP servers
2. Bump `.claude/squad/VERSION` and add a line to `.claude/squad/CHANGELOG.md`.
3. Commit and push to `main`.

**New apps** get the change immediately. **Existing apps** get a "Update squad to vX" pull request the next Monday, or straight away if you run **Actions → Sync squad → Run workflow** in that app repo. Review the changelog in the PR and merge it.

## What the sync updates, and what it leaves alone

| Squad-owned (replaced on sync) | App-owned (never touched) |
|---|---|
| `.claude/agents/`, `.claude/skills/`, `.claude/commands/` (except `local-*` files) | App code, `docs/` (except the brief template) |
| `.claude/squad/` (charter, version, changelog) | `CLAUDE.md` (project settings and app notes) |
| `.claude/settings.json`, `.mcp.json` | `README.md`, `docker-compose.yml`, `.env.example` |
| `docs/brief-template.md` | `.claude/settings.local.json` (personal, gitignored) |

- **App-specific roles or skills:** name them `local-something.md` and the sync keeps them.
- **The sync workflow can't update itself**, because GitHub doesn't let workflows change workflow files. If it changes here, the sync PR says so and you copy that one file across by hand.

## One-time machine setup (for running locally)

- **Node.js 20+, Docker Desktop, uv and Google Chrome:** these cover the Postgres, Playwright and Chrome DevTools tools.
- **Optional security scanners:** `brew install osv-scanner gitleaks semgrep`. They also run in CI.
- In Claude Code, run `/plugin install frontend-design@claude-plugins-official`.
- Export `GITHUB_PERSONAL_ACCESS_TOKEN` (optional) and `DATABASE_URL=postgresql://app:app@localhost:5432/app` in your shell profile.
- Run `/mcp` and sign in to Atlassian, Figma, Sentry and Vercel when you first need them.

Claude Code on the web and on mobile needs none of this, apart from the MCP sign-ins. Postgres, Playwright and Chrome DevTools only work there with a hosted database.

## The pipeline

research → brief (PM) → architecture (**you approve**) → UX → infrastructure (DevOps) → for each slice: backend and frontend → QA → security → PR and preview link (**you merge**)

## Safety rails

- **Blocked:** production deploys and promotions, force-pushes, hard resets, database resets, changing GitHub secrets, and reading `.env` files.
- **Postgres MCP is read-only.** Schema changes go only through migrations.
- The orchestrator never merges to `main`; you do.
