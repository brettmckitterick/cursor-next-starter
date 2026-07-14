# cursor-next-starter

Cursor + Next.js project starter: agent rules, GitHub Issues workflow, and `feature → dev → main` branching.

Use this repository as a **GitHub template** (`Use this template`), not as a product app. Scaffold Next.js after cloning if you need a runnable app.

## Stack (from rules)

Next.js + TypeScript · Vercel · Neon Postgres · Drizzle · Better Auth · Tailwind + shadcn/ui · Zod · TanStack Query + Server Actions

## First-run checklist

After **Use this template** (or cloning):

- [ ] Rename the project in `README.md` and set the product purpose in one sentence
- [ ] Replace `YOUR_ORG/YOUR_REPO` in `.cursor/rules/github-issues-workflow.mdc`
- [ ] Set `GITHUB_PAT` in your environment (or Cursor MCP auth) for the GitHub MCP in `.cursor/mcp.json`
- [ ] Create long-lived branches: `main` (prod) and `dev` (staging); default PR target = `dev`
- [ ] Protect `main` and `dev`: no direct pushes; require PRs (and reviews on `main` if not solo)
- [ ] Create issue labels: `ready`, `needs-scope`, `in-progress`, `blocked`
- [ ] Connect the repo to Vercel; Production Branch = `main`
- [ ] Optional: custom staging domain or Preview alias for `dev`
- [ ] Scaffold the Next app (`create-next-app` or equivalent) to match `stack.mdc` when you start building
- [ ] Add `.env.example` for required secrets (never commit real `.env`)
- [ ] Push a stub commit and confirm Preview + Production deploy paths work

## Workflow snapshot

```
feature/<short-name>  →  PR → dev  →  PR → main (prod)
```

Issues track intent; PRs track changes; Vercel deployments show what hit each environment.

## What’s included

| Path | Purpose |
|---|---|
| `.cursor/rules/` | Always-on agent conventions (stack, issues, branches, collaboration) |
| `.cursor/mcp.json` | GitHub MCP (`issues`, `labels`, `repos`, `pull_requests`) |
| `.gitignore` | Node/Next/Vercel/env basics |

## What’s not included

- A full Next.js app scaffold (add when the product needs it)
- Neon / Auth / CI wiring (project-specific)
