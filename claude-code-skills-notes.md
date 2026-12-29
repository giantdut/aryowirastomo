# Claude Code Skills in a TurboStarter Monorepo

Skill anatomy, progressive loading, and building your first skill, set up for the TurboStarter **Core Kit** (web + mobile + browser extension).

> **Based on:** my course notes ("Skill Anatomy & Progressive Loading" and "Install Skill Builder & Create First Skill")
> **Checked against:** Claude Code docs, TurboStarter docs, npm registry
> **Last verified:** 2026-12-29

## Contents

1. [Stack](#1-stack)
2. [Project setup](#2-project-setup)
3. [What a skill is](#3-what-a-skill-is)
4. [Anatomy of a skill](#4-anatomy-of-a-skill)
5. [Where skills live in TurboStarter](#5-where-skills-live-in-turbostarter)
6. [Progressive context loading](#6-progressive-context-loading)
7. [The 6-step skill building framework](#7-the-6-step-skill-building-framework)
8. [The feedback cycle](#8-the-feedback-cycle)
9. [Build: install Skill Builder and create a skill](#9-build-install-skill-builder-and-create-a-skill)
10. [Worked example: API endpoint skill](#10-worked-example-api-endpoint-skill)
11. [Key takeaways](#11-key-takeaways)
12. [Corrections to the course notes](#12-corrections-to-the-course-notes)
13. [Sources](#13-sources)

---

## 1. Stack

| Layer | Technology | Latest on npm (2026-12-29) |
|---|---|---|
| Runtime | Node.js | **26.x or higher** (TurboStarter requirement) |
| Package manager | pnpm | 12.31.0 |
| Monorepo | Turborepo | 2.11.18 |
| Language | TypeScript | 7.1.2 |
| Web app | Next.js / React | 16.5.3 / 19.3.1 |
| Mobile app | Expo (React Native) | SDK 58 (58.1.5) |
| Browser extension | WXT (Vite + React) | 0.21.5 |
| API | Hono | 5.0.6 |
| Data fetching | TanStack Query | 5.109.0 |
| Auth | Better Auth | 1.7.32 |
| Database | PostgreSQL + Drizzle ORM | 0.45.4 |
| Validation | Zod | 4.6.7 |
| UI | Tailwind CSS / Base UI / shadcn | 4.3.5 / 1.10.0 / 4.24.1 |
| Lint / format | Oxlint / Oxfmt | 1.100.0 / 0.85.0 |
| Tests | Vitest | 5.1.2 |
| AI agent | Claude Code | 2.1.358 |

**These are the newest published versions, not necessarily the ones your kit installs.** Start with the kit's own lockfile and take upgrades from the TurboStarter `upstream` repository. Bumping everything by hand can break tested combinations.

- Expo sets the matching React and React Native versions. Add mobile packages with `npx expo install`.
- SDK 59 is still tagged `next` on npm, so stay on SDK 58.

---

## 2. Project setup

**You need:** Node.js 26+, pnpm, a TurboStarter license, and Docker if you want the local database.

```bash
npx @turbostarter/cli@latest new -k core
cd <your-project>
pnpm dev
```

The CLI clones the kit, prepares env files, installs dependencies, connects `upstream`, and starts local services. The web app runs at `http://localhost:3000`.

### Monorepo layout

```text
your-project/
├── apps/
│   ├── web/          # Next.js
│   ├── mobile/       # Expo
│   └── extension/    # WXT
├── packages/
│   ├── api/          # API server and all feature logic
│   ├── auth/  billing/  db/  email/  storage/
│   ├── analytics/  cms/  flags/  i18n/  monitoring/
│   ├── shared/       # Shared utilities
│   └── ui/           # UI components
├── tooling/          # GitHub Actions, Oxfmt, Oxlint, TypeScript, Vitest
├── .agents/          # Shared skills, commands, agents (edit here)
├── .claude/          # Claude Code's view, symlinked to .agents/
├── AGENTS.md         # Main rules file for all AI tools
└── CLAUDE.md         # Contains only: @AGENTS.md
```

### Commands your skills will use

| Purpose | Command |
|---|---|
| Start development | `pnpm dev` |
| Lint / fix | `pnpm lint` / `pnpm lint:fix` |
| Format check / fix | `pnpm format` / `pnpm format:fix` |
| Run tests | `pnpm test` |
| Build one app | `pnpm turbo build --filter=web` |
| Generate a migration | `pnpm with-env turbo db:generate` |
| Apply migrations | `pnpm with-env pnpm --filter @workspace/db db:migrate` |

---

## 3. What a skill is

A skill is a reusable set of instructions saved as markdown. You write it once, and Claude Code can use it any time:

- **Slash command:** `/skill-name`
- **Natural language:** "help me write a school post about X"

Think of it as an SOP for an AI agent, the way you would train a new employee with a process document.

### Which file does what in this monorepo

| File | Use it for |
|---|---|
| `AGENTS.md` (root) | Rules for every task: conventions, do's and don'ts |
| `AGENTS.md` (nested, e.g. `packages/api/`) | Rules for that area only |
| `.agents/skills/<name>/SKILL.md` | A multi-step procedure, loaded only when needed |
| `CLAUDE.md` | Leave as `@AGENTS.md`, so all tools share one set of rules |

### WAT framework (Day 1)

| WAT | In this repo |
|---|---|
| Workflows | `SKILL.md` |
| Tools | `scripts/`, plus the `pnpm` commands |

Reference files are context the agent reads, not tools it runs.

---

## 4. Anatomy of a skill

```text
.agents/skills/adding-api-endpoints/
├── SKILL.md              # Required: frontmatter + steps
├── references/           # Optional: read only when needed
│   └── module-pattern.md
└── scripts/              # Optional: code the skill can run
    └── check.sh
```

- **`SKILL.md`:** the brain. YAML frontmatter (`name` and `description`) plus step-by-step instructions. Use capitals; a lowercase `skill.md` can fail on Linux and in CI.
- **Reference files:** brand guidelines, tone of voice, templates, data, code patterns.
- **Scripts:** optional Python, JS, or shell.

Claude reads the `description` to decide whether the skill fits the request, then follows the steps once the skill is invoked.

```yaml
---
name: adding-api-endpoints
description: Adds a type-safe Hono endpoint to packages/api. Use when the user asks to add, create, or expose an API route or endpoint.
---
```

- `name`: lowercase letters, numbers, and hyphens; 64 characters maximum
- `description`: what it does **and** when to use it, in third person; 1,024 characters maximum

### Where reference files go

They can sit outside the skill folder if the path is correct. In a monorepo, use this rule:

| Content | Location | Why |
|---|---|---|
| Used by one skill | Inside that skill's `references/` | Moves with the skill |
| Real code in the repo | Point to the path, e.g. an existing module in `packages/api` | A copy goes out of date |
| Rules for every task | `AGENTS.md` | Already loaded; do not repeat it |

---

## 5. Where skills live in TurboStarter

The course notes put skills in `.claude/skills/`. **In TurboStarter, create them in `.agents/skills/` instead.** `.claude/` is symlinked to `.agents/`, so one copy serves Claude Code, Cursor, Codex, and others.

| Scope | Path |
|---|---|
| Shared by the project | `.agents/skills/<name>/SKILL.md` |
| Seen by Claude Code | `.claude/skills/<name>/SKILL.md` (symlink) |
| Global, all your projects | `~/.claude/skills/<name>/SKILL.md` |

### Check the symlink first

```bash
ls -la .claude .claude/skills
```

- **`.claude/skills` (or `.claude`) is itself a symlink:** nothing more to do.
- **`.claude/skills` is a real folder with one symlink per skill:** link each new skill from the repo root:

```bash
ln -s ../../.agents/skills/<name> .claude/skills/<name>
```

### Skills already included

Check these before building your own:

| Skill | Covers |
|---|---|
| `turborepo` | Monorepo tasks and configuration |
| `better-auth-best-practices` | Authentication |
| `building-native-ui` | Expo and React Native UI |
| `native-data-fetching` | Mobile requests, caching, offline |
| `vercel-react-best-practices` | React and Next.js performance |
| `vercel-composition-patterns` | Component architecture |
| `web-design-guidelines` | UI and accessibility review |
| `find-skills` | Finding and installing more skills |

The kit also includes a `/setup-new-feature` command and a read-only `code-reviewer` subagent.

---

## 6. Progressive context loading

| Level | What loads | When | Approximate cost |
|---|---|---|---|
| 1. Metadata | Name and description | Always, for every skill | ~100 tokens **per skill** |
| 2. Full skill | The whole `SKILL.md` | When the request matches | 1,000-2,000 tokens is a good target; stay under 5,000 |
| 3. Resources | Reference files, scripts | Only if the task needs them | File length when read; scripts cost only their output |

**Having 20+ skills is cheap, but not free.** The skill list is limited to 1% of the context window. Past that, Claude Code drops descriptions, starting with the skills you use least, and those become harder to trigger by natural language.

You start with 8 included skills, so your own add to that. Run `/skill-doctor` to see the cost and usage of each one.

---

## 7. The 6-step skill building framework

| Step | Question | Example in this repo |
|---|---|---|
| 1. Name and trigger | What is it called? What would I say to start it? | `adding-api-endpoints`; "add an endpoint for posts" |
| 2. Goal | In one sentence, what does it produce? | A validated, authenticated, registered Hono endpoint with a test |
| 3. Process | Done by hand, what are the steps, in order? | Schema → query → router → register → test |
| 4. Reference files | What context does it need? | An existing module in `packages/api` |
| 5. Rules | What could go wrong? | Missing auth, unvalidated input, unreviewed migration |
| 6. Self-improvement | How do I run it, watch it, and improve it? | Three test prompts, each with an expected result |

---

## 8. The feedback cycle

**Invoke → watch the agent work → give feedback → it updates the skill → repeat**

You will not write a perfect skill on the first try. Sit and watch the first few runs:

| You see | Fix |
|---|---|
| Searching the whole monorepo each time | Hardcode the folder path in `SKILL.md` |
| Looking up the same ID or data repeatedly | Put it in a reference file (never secrets or API keys) |
| Reading files for the wrong app | State the scope: `apps/web`, `apps/mobile`, or `apps/extension` |
| Building or testing everything | Use `--filter` for the affected package |
| Skipping a step | Make it a numbered step with a check |

The course says output is consistently great by run 10-20. Use a test instead of a run count: the skill is ready when it passes all three test prompts in **fresh sessions**.

---

## 9. Build: install Skill Builder and create a skill

**Goal:** install the community Skill Builder, then use its guided Q&A to create your first custom skill.

### Before you start

- [ ] Claude Code set up in VS Code (Day 1)
- [ ] TurboStarter project created and `pnpm dev` working
- [ ] Skill Builder files downloaded from the [Claude Code Skills Library](https://www.skool.com/ai-automation-society/classroom/2f7c4aea?md=42aa5f3c51eb47b08b25a7fcb53b8b13)
- [ ] Downloaded files read through; skills can run code on your machine

### Steps

1. Open the TurboStarter project **root** in VS Code, not `apps/web`.
2. Create a branch and the skill folder:

   ```bash
   git switch -c feat/first-skill
   mkdir -p .agents/skills/skill-builder
   ```

3. Move the Skill Builder files (`SKILL.md` and `reference.md`) into that folder. Rename `skill.md` to `SKILL.md` if needed.
4. Check the symlink ([section 5](#5-where-skills-live-in-turbostarter)).
5. Ask Claude Code: "I added a new skill called skill-builder. Can you see it?" If not, run `/reload-skills`.
6. Say: "Let's run that skill to build a new one together. Save it in `.agents/skills/`."
7. Answer its questions: the problem, the output, the trigger, the steps, the reference files, and the output format.
8. Test the new skill with a simple prompt.
9. Watch it work. Note where it is slow, wasteful, or wrong.
10. Give feedback, let it update the skill, and run it again. Repeat 2-3 times.
11. Commit the skill and its symlink together.

### Skill ideas

**From the course**

- A LinkedIn post writer that uses your tone of voice
- A project briefing skill that summarizes a folder of files
- A branded infographic generator
- A daily planning skill that checks your calendar and tasks

**For this monorepo**

- Add an API endpoint ([worked example](#10-worked-example-api-endpoint-skill))
- Add translations for a new screen in `packages/i18n`
- Bring a web feature to the mobile app

### Done when

- [ ] The skill triggers by `/name` and by natural language
- [ ] It has run at least twice, with feedback applied
- [ ] It passes three test prompts in fresh sessions
- [ ] `pnpm lint` and `pnpm test` pass on the code it produced

---

## 10. Worked example: API endpoint skill

Save as `.agents/skills/adding-api-endpoints/SKILL.md`:

```markdown
---
name: adding-api-endpoints
description: Adds a type-safe Hono endpoint to packages/api, with validation, auth, and a test. Use when the user asks to add, create, or expose an API route or endpoint.
---

# Adding API endpoints

## Before coding
1. Read the root `AGENTS.md`, and `packages/api/AGENTS.md` if it exists.
2. Open one existing module in the `modules` folder of `packages/api`. Copy its structure, naming, and imports.
3. Confirm with the user: resource name, HTTP method, and who may call it.

## Steps
1. Create the module folder `modules/<resource>/`.
2. Define Zod schemas for all input.
3. Write database access in `queries.ts`. Import the client from `@workspace/db/server` and tables from `@workspace/db/schema`.
4. Write `router.ts`:
   - Validate input with `validate("query", schema)` or `validate("json", schema)`.
   - Put `enforceAuth` before validation, unless the user confirmed the route is public.
5. Register the router in the API `index.ts` with `.route("/<resource>", <resource>Router)`.
6. Add tests for: valid input, invalid input, and a signed-out user.
7. Run `pnpm lint`, `pnpm format`, and `pnpm test`. Fix failures and rerun.

## Rules
- MUST NOT create a public route without the user's confirmation.
- MUST filter user-owned data by the signed-in user. `enforceAuth` alone does not do this.
- MUST NOT apply or reset migrations. If the schema changes, run `pnpm with-env turbo db:generate`, show the SQL, and stop.
- MUST NOT edit `.env` files or print their values.

## Output
List the files changed, the endpoint path and method, its auth rule, and the check results.
```

### Test prompts

| # | Prompt | Expected result |
|---|---|---|
| 1 | "Add an endpoint to list my posts" | GET route with `enforceAuth`, returning only the user's own posts |
| 2 | "Create a route to save a new post" | POST route, Zod-validated body, invalid input tested |
| 3 | "Expose a public endpoint for published posts" | Asks to confirm public access before writing code |
| 4 | "Change the button color on the home page" | Skill does **not** trigger |

Test 1 assumes a `posts` table exists. If it does not, the skill should generate the migration, show it, and stop.

---

## 11. Key takeaways

- Skills are SOPs for your AI agents.
- In TurboStarter, edit `.agents/skills/`. Claude Code reads it through `.claude/skills/`.
- Keep `SKILL.md` under 500 lines and move detail to reference files.
- Save docs you use often as markdown instead of fetching them each run. Date the copy so you know when it is stale.
- For current kit docs, connect the TurboStarter docs MCP server: `https://www.turbostarter.dev/mcp`.
- Optimize by hardcoding paths and IDs, delegating to subagents, and using `--filter`.
- Skills follow an open standard and work in other AI tools. Stick to basic frontmatter (`name`, `description`), because some Claude Code fields are not supported elsewhere.

---

## 12. Corrections to the course notes

| Course notes | This version | Why |
|---|---|---|
| `skill.md` | `SKILL.md` | Documented file name |
| Create in `.claude/skills/` | Create in `.agents/skills/` | TurboStarter's shared source |
| ~100 tokens across all skills | ~100 tokens per skill | Cost grows with each skill |
| 20+ skills don't slow it down | Cheap, with a 1% limit on the list | Descriptions are dropped past it |
| Tools = scripts and references | Tools = scripts and commands | References are read, not run |
| Great by run 10-20 | Passes three test prompts | A run count does not prove quality |
| Works anywhere, it's just markdown | Basic format works anywhere | Some fields are Claude Code only |

**Not verified:** the Skill Builder download, the course video, and the private TurboStarter source code. Paths and commands come from its public docs, so confirm them in your copy.

---

## 13. Sources

- Course notes, AI Automation Society
- [Claude Code: Extend Claude with skills](https://code.claude.com/docs/en/skills)
- [Claude: Skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)
- TurboStarter: [AI-assisted development](https://www.turbostarter.dev/docs/web/installation/ai-development) · [Project structure](https://www.turbostarter.dev/docs/web/installation/structure) · [Tech stack](https://www.turbostarter.dev/docs/web/stack) · [Development](https://www.turbostarter.dev/docs/web/installation/development) · [Commands](https://www.turbostarter.dev/docs/web/installation/commands) · [New endpoint](https://www.turbostarter.dev/docs/web/api/new-endpoint) · [CLI](https://www.turbostarter.dev/docs/extension/cli) · [Changelog](https://www.turbostarter.dev/changelog)
- [TurboStarter Edge Kit: AI-assisted development](https://www.turbostarter.dev/edge/docs/installation/ai-development) (source of the per-skill symlink command)
- npm registry, for package versions

The worked example, its test prompts, the monorepo skill ideas, and the "you see / fix" table are additions, not from these sources.
