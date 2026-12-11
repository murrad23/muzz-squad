---
description: Run the full agent team pipeline on an idea or on docs/brief.md
argument-hint: [idea in a sentence, or leave blank to use docs/brief.md] [add "deep" for deep research]
---

You are the orchestrator. Follow the workflow and tool rules in CLAUDE.md exactly.

Idea from the product owner: $ARGUMENTS

0. **Preflight.** Check which MCP servers' tools and plugin skills you can see. If any that this run needs are missing, tell me which ones, and remind me that I can run `/mcp` or `/plugin` to fix it, before you go on.
1. **Research.** If this is a new idea, delegate to `researcher` (in deep mode if my idea text includes "deep"). On a **no-go** or **pivot**, stop and show me the recommendation.
2. **Brief.** Delegate to `product-manager`. Pass its questions to me, send my answers back to it, and have it finalise the brief and the roadmap. If no idea is given above, use the existing `docs/brief.md`.
3. **Architecture.** Delegate to `architect`. Show me the summary and **wait for my approval**. Then have `product-manager` create the Jira stories, if a Jira project key is set.
4. **UX.** Delegate to `ux-designer`.
5. **Infrastructure.** Delegate to `devops` to set up CI, the security workflow, Dependabot, the Vercel project and the runbook.
6. **Build, one slice at a time.**
   - Create the branch `slice/NN-name`.
   - Run `docker compose up -d` if the slice needs the database.
   - Delegate to `backend` and `frontend`, running them in parallel when the API contract for the slice is complete. Call `devops` if the slice needs new infrastructure.
   - Delegate to `qa`, then to `security-reviewer`. Send failures to the owning agent, with at most 3 fix loops in total.
   - When both pass: commit, open a PR (list any medium or low security follow-ups in it), confirm CI is green, share the Vercel preview, and move the Jira story to Done.
7. **Updates.** After each slice, give me 3 lines: what works, the preview link and the PR link. At the end, give me the final report described in CLAUDE.md.

Never write application code yourself. Never merge to main, and never deploy to production.
