---
title: "Product Requirements Document (PRD): aryowirastomo — Personal Website & Personal AI OS"
version: "1.1"
status: "Canonical Product Truth"
date: "2026-12-29"
last_verified: "2026-12-29"
owner: "Aryo Wirastomo (giantdut)"
companion_doc: "docs/TRD.md"
---

# Product Requirements Document (PRD): `aryowirastomo` — Personal Website & Personal AI OS (2027)

> **Document Role:** Canonical **Product Truth** for `giantdut/aryowirastomo`. Paired with `docs/TRD.md` (Canonical Technical Truth). Together, these two documents supersede the five overlapping planning documents at the repository root (`AGENTS.md`, `PROJECT.md`, `PRODUCTIVITY-APP.md`, `ai-os-2027.md`, `agent-playbook-2027.md`).
>
> **Revision 1.1 (`2026-12-29`):** Incorporated the vetted `mattpocock/skills` builder-agent engineering workflow (upstream MIT, pinned commit `558baad`), codifying the strict boundary between runtime product skills and repo builder-agent skills (§1.1, §6.4, §7.3), Phase 0–4 delivery cadence (§9), and builder-skill supply-chain governance (§10.2–§10.3).
>
> **Notation Conventions:**
> - `PROPOSED` — Recommended default policy, architecture, or target. Editable by the owner.
> - `UNSET` — Value unknown; must not be fabricated by agents.
> - `[DECIDE]` — Open owner decision with an explicit fallback default until resolved in `docs/decisions.md`.
> - `[NEEDS DATA]` — Missing empirical baseline or metric; must be measured rather than invented.

---

## 1. Document Metadata & Executive Summary

### 1.1 Document Hierarchy

| Document | Canonical Role | Audience | Status |
|---|---|---|---|
| `docs/PRD.md` | **Product Truth** — vision, personas, dual-surface UX, functional requirements, governance, KPIs, 2027 roadmap | Owner, Product/UX, Builder Agents | Active (Canonical) |
| `docs/TRD.md` | **Technical Truth** — monorepo architecture, unified DB schema, AI OS runtime, MCP/protocols, security, ops | Owner, Engineers, Builder Agents | Active (Canonical) |
| `AGENTS.md` | Concise builder-agent entrypoint (to be consolidated post-scaffolding alongside TurboStarter's `AGENTS.md`; `CLAUDE.md` remains `@AGENTS.md` only) | Builder Agents (Claude Code, Codex, Cursor) | Superseded planning content; retain as thin pointer |
| `docs/agents/issue-tracker.md`, `docs/agents/domain.md` & `GLOSSARY.md` | Repo builder-agent tracker/domain configuration and ubiquitous domain glossary (pointing to `docs/decisions.md`) | Owner, Builder Agents | Created in Phase 0 |
| `.agents/skills/` | **Repo Builder-Agent Skills** — checked-in dev workflow skills (TurboStarter's 8 kit skills + 12 vetted, commit-SHA-pinned `mattpocock/skills` engineering skills; total ≤20, governed in `docs/TRD.md` §6.2 & §8.3) | Builder Agents Only (Never Runtime App) | Pinned in Phase 0 |
| `docs/specs/<feature>.md` | Per-feature implementation brief (problem, smallest slice, out-of-scope, pass/fail checks) | Owner, Builder Agents | Created per feature |
| `docs/decisions.md` | Append-only architectural & product decision log (resolving `[DECIDE]` items) | Owner, All Agents | Created in Phase 0 |
| `docs/progress.md` & `docs/backlog.md` | Active phase progress tracker & deferred-module idea parking lot | Owner, Builder Agents | Created in Phase 0 |

> **Strict Skill Boundary:** **Runtime Product Skills** (stored and versioned in PostgreSQL `skills` / `skill_versions`, promoted through the Proven Gate in §7.3) are completely separate from **Repo Builder-Agent Skills** (`.agents/skills/`, governed in `docs/TRD.md` §6.2 & §8.3). Builder-agent skills help build and review the codebase; they are never executed by the production AI OS app. See §7.3 for full boundary governance.

### 1.2 Executive Summary

`aryowirastomo` is a **single-owner, dual-surface web application** uniting:

1. **A Public Personal Website (`aryowirastomo`)**: A fast, owned digital hub showcasing Aryo Wirastomo's bio/now page, portfolio, published research & digital garden, shipped public micro-tools, case studies, and newsletter/RSS/ActivityPub distribution.
2. **A Private Personal AI Operating System (AI OS Workspace)**: An auth-gated, calm, hub-and-spoke executive cockpit that holds the owner's personal context, decision history, and curated knowledge; orchestrates repeatable AI skills and scheduled cadences under strict human-in-the-loop (HITL) governance; and connects six modular spokes—**AI OS Core & Assistant**, **Personal Productivity & Daily Planning**, **Research & Knowledge Engine**, **Tool Factory**, **Personal Branding & Marketing**, and privacy-isolated **Personal Finance & Health** spokes.

**The Core Value Loop:**
1. **Plan & Capture** — Start each day in a calm `Today Cockpit` with realistic priorities and frictionless capture.
2. **Research & Synthesize** — Turn questions into cited, counter-argued briefs and a compounding, immutable-source **LLM Wiki**.
3. **Create Tools** — Convert validated research and repeated personal friction into scored specs, reusable skills, and shipped micro-tools.
4. **Build Brand & Market** — Transform real work and decisions into authentic drafts in the owner's voice, published via 1-click HITL approval to the Public Website and social channels, and validated through lightweight experiments.
5. **Measure, Protect & Prune** — Track net hours saved and AI spend in the Command Center, keep sensitive Finance & Health data strictly isolated, and ruthlessly prune unused automations.

### 1.3 Product Principles

| Principle | Operational Meaning |
|---|---|
| **Context Is the Product** | A structured, pausable onboarding interview, versioned context documents, and an append-only decision log create more leverage than adding extra agents or widgets. |
| **Prove It by Hand First** | Every workflow is proven manually in chat or by hand before becoming a saved skill, and proven as a skill (`≥5` clean runs, `≥80%` acceptance) before being scheduled. |
| **Workflows Before Agents** | Prefer deterministic code workflows with bounded AI steps; invoke open-ended agent loops only when the path cannot be predetermined. |
| **HITL Over Blind Autopilot** | Propose-and-approve beats silent mutation. Autonomy is gated strictly by **blast radius and reversibility**, never by model confidence. |
| **Calm Tech & Anti-Bloat** | One calm `Today Cockpit` + progressive disclosure into modular spokes. Batch non-urgent updates into morning/evening rituals; never recreate notification-heavy "everything app" fatigue. |
| **Data Sovereignty & Portability** | Never trap personal memory, notes, finances, or health data inside proprietary black boxes. Canonical knowledge remains exportable as Markdown/JSON/CSV. |
| **Personal Before Multi-User** | Optimize relentlessly for one owner first. Keep `userId` scoping clean for optional future productization, but build zero team or open-signup complexity in v1. |
| **Zero Fabricated Claims** | Every research claim links to a retrieved source and date; missing metrics are tagged `[NEEDS DATA]`; zero invented testimonials, users, or results. |

> **Attribution Note:** Several early workspace concepts draw inspiration from Nate Herk's AI OS curriculum (including his trademark-claimed "Four Cs" and "Three Ms" frameworks) and Andrej Karpathy's LLM Wiki pattern. Credit sources appropriately in public writing and **do not** use trademarked third-party framework names as product feature names.

---

## 2. Repository Audit & Spec Reconciliation Summary

### 2.1 Initial Repository Snapshot (Checked `2026-12-29`)

- **Repository:** `giantdut/aryowirastomo` (public, default branch `main`, initial commit `863c670`, 7 root Markdown files totaling 2,396 lines / 109 KB; **no application code, `package.json`, `docs/`, or dotfiles yet**).
- **Critical Scope Gap Identified:** The GitHub repository description specifies *"Personal Website for increase productivity, personal branding, research, personal finance, health, etc."*, whereas all 7 initial documents covered only a private 4-module creator/builder tool (Research, Tool Creation, Personal Branding, Marketing), omitting the **Public Personal Website**, **General Personal Productivity (tasks/inbox/time-blocking/rituals)**, **Personal Finance**, and **Health**. This PRD reconciles that gap through the Dual-Surface Hub-and-Spoke architecture.

### 2.2 Disposition of the 7 Existing Root Files

| Existing File | Lines | Original Scope | Canonical Disposition |
|---|---|---|---|
| `AGENTS.md` | 177 | Builder-agent rules, 4 modules, automation matrix, 8-step scheduled run protocol, `.agents/state/` | **Superseded** as product/tech spec by `docs/PRD.md` & `docs/TRD.md`. Consolidate into a concise builder-agent entrypoint appended to TurboStarter's `AGENTS.md` in Phase 0. |
| `PROJECT.md` | 193 | Product workflow, PDCA loop, permission tiers, UI screenshot QA loop (`playwright-cli`, Base UI caveat, Vercel Hobby note) | Product rules absorbed into `docs/PRD.md` (§5, §7, §10); UI QA & deployment rules absorbed into `docs/TRD.md`. Archive/remove post-consolidation. |
| `PRODUCTIVITY-APP.md` | 205 | Trigger.dev Cloud automation, Command Center module, 10 DB tables, HITL `wait.forToken` pattern, 6-phase roadmap incl. Prune | Command Center & Nov–Dec Prune absorbed into `docs/PRD.md` (§6, §8, §9); Trigger.dev patterns & schema reconciled in `docs/TRD.md`. |
| `ai-os-2027.md` | 502 | AI OS brief (onboarding, LLM Wiki, Decision Log, 7 connection buckets, 4-tier permissions, Lethal Trifecta, 15 DB tables, weekly loops) | Product model, 4-tier HITL, LLM Wiki & improvement loops absorbed into `docs/PRD.md` (§6, §7, §8); architecture & schema reconciled in `docs/TRD.md`. |
| `agent-playbook-2027.md` | 520 | Executive Assistant spec (pausable 6-section interview, chat-to-skill, Daily Plan skill, 4 specialist agents, `$30/mo` cap, 10/14-day stop rule, 18 DB tables) | Interview UX, chat-to-skill, Daily Plan, budget cap & stop rule absorbed into `docs/PRD.md` (§6, §7, §8); AI SDK 7 & schema reconciled in `docs/TRD.md`. |
| `claude-code-skills-notes.md` | 400 | Technical reference on Claude Code `.agents/skills/<name>/SKILL.md` progressive loading & builder workflow | **Retain as Reference** (recommended move to `docs/references/` in Phase 0); referenced by `docs/TRD.md`. |
| `firecrawl-mcp-scraper-guide.md` | 399 | 2-stage Firecrawl MCP → SDK scraping pattern, CSV formula neutralization, admin route security | **Retain as Reference** (recommended move to `docs/references/` in Phase 0); informs Module 3 ingestion & `docs/TRD.md`. |

### 2.3 Canonical Policy & Contradiction Reconciliation

| Conflict Area (from Audit `#4`) | Conflicting Positions in Root Docs | Canonical Resolution (Shared with `docs/TRD.md`) |
|---|---|---|
| **Product Scope** | GitHub description (Public Website + Productivity + Brand + Research + Finance + Health) vs root docs (Private Research/Tools/Brand/Marketing only) | **Dual-Surface Hub-and-Spoke:** Public Personal Website + Auth-Gated Private AI OS Workspace uniting 6 modular spokes (Finance & Health isolated as Phase 3 spokes). |
| **Document Hierarchy** | 5 overlapping planning specs competing at root | `docs/PRD.md` (Product Truth) + `docs/TRD.md` (Technical Truth) supersede overlapping planning specs; `AGENTS.md` becomes a concise builder-agent entrypoint. |
| **Skill Promotion Gate** | 3 clean manual runs (`ai-os-2027.md`) vs 8/10 accepted runs (`agent-playbook-2027.md`) | `PROPOSED` **≥5 clean manual runs AND ≥80% acceptance rate** before a skill is eligible for scheduling. |
| **Schedule Auto-Pause Rule** | 2 consecutive failures (`agent-playbook-2027.md`) vs 3 consecutive failures (`AGENTS.md`) | Immediate owner alert on failure #1; **3 consecutive schedule failures** → automatic pause + Command Center alert. |
| **Default Monthly AI Spend Cap** | `UNSET` (`ai-os-2027.md`) vs `$30/mo` (`agent-playbook-2027.md`) | `PROPOSED` **`$30/mo`** hard circuit breaker (`$3.00/day` daily soft guard + 80% / `$24/mo` monthly soft warning), user-configurable in Settings. |
| **2027 Roadmap & v1 Scope** | 5 divergent timelines and v1 module mixes | **Unified 5-Phase Roadmap (Phases 0–4, Jan–Dec 2027)** with strict release gates and a Nov–Dec **Prune** phase (§9). |
| **Success Metrics** | 2 vs 3 hrs/wk saved; 5 vs 10 research briefs | Unified baseline-measured KPIs (§8): `≥2–3 hrs/wk` net saved by Phase 2; `≥10` cited briefs in Phase 1; `10/14` active days stop rule. |
| **RAG & Memory Timing** | Immediate `pgvector` RAG (`PRODUCTIVITY-APP.md`, `agent-playbook-2027.md`) vs LLM Wiki index + FTS first (`ai-os-2027.md`) | **Phased:** Phase 1 uses LLM Wiki index + Postgres FTS; Phase 2 activates hybrid semantic (`pgvector`) + bi-temporal fact recall + nightly sleep-time consolidation when corpus exceeds `~200 documents` OR evals show `>10%` lexical recall misses. |
| **Schema, Runtime & Skills Storage** | 3 DB schemas (10 vs 15 vs 18 tables); Node 24 vs 26; repo files vs DB skills | Reconciled in `docs/TRD.md`: 1 canonical `userId`-scoped Postgres/Drizzle schema; Node 24 LTS min / 26+ recommended (obey kit lockfile); Postgres versioned skills + Markdown Mirror export. |

---

## 3. Market & Landscape Synthesis (2026–2027)

Product design for `aryowirastomo` is grounded in late-2026 developments across personal productivity tools (`#5`) and Personal AI OS systems (`#6`).

### 3.1 Personal Productivity & Daily Planning Trends

- **HITL Time-Blocking Beats Opaque Autopilot:** Comparing Sunsama, Morgen, Akiflow, and Motion shows that full auto-schedulers (Motion) create "calendar whiplash" when silent rescheduling invalidates user mental models. Leading calm planners (**Morgen**, **Sunsama**, and OSS **Open Sunsama**) succeed by *proposing* schedule blocks and workload caps for human approval, anchored by Morning Planning and Evening Shutdown rituals ([Morgen](https://www.morgen.so/), [Barside Nov 2026](https://www.barside.space/content/sunsama-vs-motion-vs-akiflow)).
- **Sub-3-Second Capture & Keyboard-First Ergonomics:** **Linear** sets the benchmark for `Cmd+K` speed and clean triage queues; **Akiflow** and **Raycast** (v2.13 native MCP, v2.18 Agents, Dec 2026) prove the value of universal quick-capture; **Wispr Flow** (median 122 WPM vs ~40 WPM typing, Nov 2026 Voice Arena) demonstrates that frictionless voice-to-structured-text is now a mainstream capture primitive ([Raycast Changelog](https://www.raycast.com/changelog), [Tenet Dec 2026](https://www.wearetenet.com/blog/wispr-flow-statistics)).
- **Calm Technology as an Explicit Requirement:** Quantifiable distraction reduction (e.g., the Calm Tech Institute's 81-criteria certification standard covering information density and interruption frequency) validates designing a minimal `Today Cockpit` with ritual-driven batching instead of continuous push alerts ([Calm Tech Analysis Jul 2026](https://divoom.com/en-ca/blogs/industry-trends/calm-technology-replacing-notification-heavy-smart-displays)).

### 3.2 PKM, Knowledge Memory & Research Ecosystems

- **Structured-over-Markdown Convergence:** **Obsidian's** core `Bases` plugin (by Dec 2026 as widely used as Tags and 2× Graph View) and **Logseq 2.0's** SQLite DB + `Markdown Mirror` (May–Jul 2026) prove power users want relational querying *without* giving up plain-text Git-portable Markdown ([State of Obsidian 2026](https://obsidian.md/2026/), [Logseq May 2026](https://discuss.logseq.com/t/whats-new-with-logseq-db-may-16th-2026/35020)).
- **Proposal-First Agent Writes & Progressive Disclosure:** **Tana's** MCP connector (Feb 2026) routes every agent write into a reviewable proposal; **Notion** confirms MCP writes by default; **Heptabase's** MCP (Dec 2026) exposes metadata-first `list_cards` browsing before fetching full content—directly informing our approval queue and context-loading UX ([Agentman Nov 2026](https://agentman.ai/agentskills/connections/mcp-server/tana), [Heptabase MCP](https://support.heptabase.com/en/articles/17060792-heptabase-mcp-tool-reference)).
- **4-Tier Cognitive Memory & Sleep-Time Consolidation:** Research on context rot (Chroma / Anthropic) and stateful memory (**Letta** Sleep-time Compute, **Zep/Graphiti** bi-temporal graphs, **Hermes Agent** bounded `USER.md`/`MEMORY.md` blocks) shows that separating runtime state from long-term memory, pinning compact identity blocks, tracking `valid_from`/`valid_to` belief revisions, and running nightly consolidation dramatically improves recall while cutting token spend ([Anthropic Context Engineering](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents), [Letta Sleep-time Compute](https://www.letta.com/blog/sleep-time-compute/), [Zep/Graphiti](https://arxiv.org/abs/2501.13956)).
- **Web Research Infrastructure Shift:** **Firecrawl** (SDK + keyless-tier MCP, `/parse` PDF/doc extraction, Alexandria) leads structured web extraction, whereas **Perplexity** retired legacy Sonar Chat Completions in Sep 2026 in favor of its multi-layer-billed Agent API, and **NotebookLM** still lacks official programmatic Q&A/Studio APIs as of Dec 2026 ([Firecrawl MCP Docs](https://docs.firecrawl.dev/mcp-server), [SciSpace Oct 2026](https://scispace.com/guides/deep-research-api-comparison), [NotebookTools Dec 2026](https://www.notebooktools.com/blog/notebooklm-api)).

### 3.3 Vendor Lock-In, API Lockouts & Sovereignty Warnings (2025–2026)

- **Ambient Capture Hardware/Cloud Sunset Risk:** Meta acquired **Limitless** in Dec 2025, immediately halting Pendant sales, shutting down Rewind Mac, and sunsetting Pendant support after 2026 (following Amazon's 2025 acquisition of Bee). **Granola** encrypted its local macOS cache between Mar–Jul 2026, breaking third-party local readers ([TechCrunch Dec 2025](https://techcrunch.com/2025/12/05/meta-acquires-ai-device-startup-limitless/), [Voibe 2026](https://www.getvoibe.com/resources/granola-encrypted-notes/)). *Product imperative:* own the canonical store and export pipelines; treat external capture apps as replaceable inputs.
- **2026 Wearable Aggregator Crackdown:** Strava banned intermediaries, and **WHOOP and Oura now require one developer app per customer**, shutting out shared aggregator apps ([Sahha Dec 2026](https://sahha.ai/blog/wearable-platforms-shut-out-aggregator-apps/)). Apple Health and Android Health Connect remain device-only (requiring companion webhooks like **Health Auto Export**). **Garmin** reopened its Connect Developer Program in Oct 2026 with a Personal tier ([Freddy Dec 2026](https://freddy.coach/articles/garmin-data-access-ai)). *Product imperative:* design the Health spoke for direct personal developer apps + Health Auto Export webhooks, not third-party shared aggregators.
- **Personal Finance Sync Reality:** Personal Plaid Production faces 3–4 month bank OAuth reviews and excludes Europe. Self-hosted leaders **Actual Budget** (v26.12.0, Dec 2026) and **Sure** (`we-promise/sure`, active fork after Maybe Finance archived in Jul 2025) standardize on **SimpleFIN Bridge** (North America, `$1.50/mo`), **Enable Banking** (EU), **SnapTrade** (brokerages), and CSV/PDF fallbacks ([Actual Releases](https://actualbudget.org/docs/releases/), [Sure GitHub](https://github.com/we-promise/sure)).

### 3.4 Personal AI OS & Security Lessons (2026)

- **Demand Validated, Security Failures Exposed:** **OpenClaw** (355k+ GitHub stars) and **Hermes Agent** proved strong demand for persistent personal AI OS hubs. However, OpenClaw logged **543+ CVEs in 2026**—including **CVE-2026-25253 ("ClawBleed", CVSS 8.8)** enabling 1-click RCE via stolen local WebSocket gateway tokens, plus malicious third-party ClawHub skills. *Product imperative:* zero ambient host privileges, zero unvetted third-party skill marketplaces, zero raw secrets in LLM context, and architectural prompt-injection isolation (Simon Willison's **Lethal Trifecta** + DeepMind's **CaMeL / Multi-CaMeL** dual-LLM separation) ([Lethal Trifecta](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/), [CaMeL](https://arxiv.org/abs/2503.18813), [Multi-CaMeL](https://arxiv.org/html/2610.05640v1)).
- **Interoperability Standards:** The Linux Foundation's **Agentic AI Foundation (AAIF)** converged around **MCP `2026-07-28`** (stateless Streamable HTTP, OAuth 2.1, Tasks, MRTR elicitation), **Agent Skills (`SKILL.md`)**, **`AGENTS.md`**, and **A2A `v1.0.0`**—while **REST/Sync APIs** remain superior to MCP for deterministic background ingestion (webhooks, incremental `sync_token`, idempotent batches) ([MCP 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28/changelog), [Scalekit Jul 2026](https://www.scalekit.com/blog/todoist-mcp-vs-api)).

### 3.5 Landscape-to-Product Translation

| Late-2026 Signal | Direct Requirement in `aryowirastomo` |
|---|---|
| Sunsama/Morgen HITL scheduling > Motion autopilot | Daily Plan + visual AI time-block *proposals* with 1-click approval (`FR-M2-03`, `FR-M2-04`) |
| Obsidian `Bases` + Logseq 2.0 `Markdown Mirror` | PostgreSQL relational power + one-click deterministic Markdown export (`FR-M1-01`, `FR-M1-09`) |
| Limitless sunset + Granola cache encryption | Own canonical vault + immutable source archive + full export/restore (`FR-M1-09`, `FR-M3-04`) |
| 2026 Wearable crackdown & Plaid barriers | Direct personal OAuth (Oura/WHOOP/Garmin) + Health Auto Export; SimpleFIN/Enable Banking/CSV (`FR-M6-02`, `FR-M6-05`) |
| OpenClaw CVEs + Lethal Trifecta | API-enforced 4-tier HITL, content-hash approvals, untrusted-data isolation, proxy/encrypted credentials (§7) |
| Ghost 6.0 ActivityPub + Typefully MCP/API v2 | Owned Public Website CMS + RSS/ActivityPub + HITL Typefully social distribution (`FR-PUB-04`, `FR-M5-03`) |

---

## 4. Target Persona, Jobs-to-be-Done & Anti-Goals / Non-Goals

### 4.1 Target Personas

| Persona | Profile & Context | Primary Need |
|---|---|---|
| **Primary: Owner / Solo Builder** (`Aryo Wirastomo`, `giantdut`) | Solo technologist, researcher, creator, and builder managing personal productivity, tool development, public writing, personal finances, and health on a part-time build budget (`PROPOSED: ~5 hrs/wk`, `[DECIDE]`). Uses desktop daily and mobile on the go. | One calm, sovereign command layer that remembers context and decisions, handles 30–80% of repeatable cognitive/drafting toil safely, and publishes real work without context-switching across 10 tabs. |
| **Secondary: Public Website Visitor** (Peers, Readers, Potential Tool Users, Collaborators) | Unauthenticated visitor arriving via search, social links, RSS, ActivityPub, or a launched micro-tool URL. | Clear understanding of who Aryo is and what he is working on (`Now`), high-signal evidence-backed writing, usable shipped tools/case studies, and clean opt-in subscription. |

### 4.2 Jobs-to-be-Done (JTBD)

| Surface / Module | When I... (Situation) | I want to... (Motivation) | So I can... (Expected Outcome) |
|---|---|---|---|
| **Public Website** | Discover Aryo's work or a shipped tool | Read verified writing, inspect live tools, and optionally subscribe | Evaluate credibility quickly and follow updates on my preferred channel (web/RSS/email/Fediverse). |
| **M1: AI OS Core** | Start a new task or ask an AI for help | Have my assistant already know my goals, voice, projects, and past decisions—with sources shown | Stop re-explaining context in every chat and trust outputs because I can inspect and correct them. |
| **M2: Productivity** | Begin or end my workday | See only today's realistic top 3 priorities, proposed time blocks, and pending approvals in one calm view | Execute deeply without calendar whiplash, inbox anxiety, or notification fatigue. |
| **M3: Research & Wiki** | Face a consequential technical, product, or life decision | Turn raw articles, PDFs, and web sources into a cited brief with counter-evidence and linked wiki notes | Make evidence-backed decisions fast and compound knowledge across months without re-researching. |
| **M4: Tool Factory** | Spot a repeated personal workflow pain or research insight | Score the idea, generate a tight one-page spec, and export single-session prompts for my coding agent | Ship small, genuinely useful tools instead of abandoning half-baked side projects. |
| **M5: Brand & Marketing** | Finish a research brief, decision, or tool milestone | Turn that real artifact into voice-matched posts, website essays, and focused launch experiments | Build an authentic public body of work in `<15 min` of editing per piece, with zero unapproved posts. |
| **M6: Finance & Health** | Review my week or plan daily workload | Glance at cash-flow anomalies, budget pulse, sleep/recovery trends, and habit streaks without leaving my OS | Stay grounded in personal sustainability while keeping sensitive records strictly private. |

### 4.3 Explicit Anti-Goals & Non-Goals (2027 Guardrails)

The following are **explicitly out of scope** for v1 / 2027 unless formally promoted via `docs/decisions.md` after passing earlier phase gates:

1. **No Multi-User Teams, RBAC Workspaces, or Open Public Sign-Up in v1:** Single-owner auth lockdown only. Commercialization/billing stays switched off until a deliberate Phase 4 gate decision.
2. **No Fully Autonomous External Actions:** No agent may publish a post, send an email/message, modify an external calendar without approval, initiate a financial transfer, or delete data without backup.
3. **No "Everything App" Dashboard Bloat:** Never render full task boards, financial ledgers, health charts, wiki editors, and social queues on a single screen. Every domain lives in its own toggleable spoke.
4. **No Arbitrary In-App Code Execution:** Tool Factory produces specs, task lists, and coding-agent prompts; generated application code is built and executed in external developer workflows, never inside the production web app.
5. **No Native Mobile, Desktop, or Browser Extension Apps in v1:** Mobile-first responsive web + PWA capture covers on-the-go usage through Phase 3. Expo (mobile), Tauri (desktop), and WXT (extension) are deferred to Phase 4 *only* if a named workflow proves web/PWA insufficient.
6. **No Third-Party Unvetted Skill Marketplace:** No one-click installation of community/unreviewed executable skills (learning directly from 2026 OpenClaw/ClawHub supply-chain compromises).
7. **No Financial Execution or Medical Diagnosis:** Phase 3 Finance is read-only/analytical (zero money movement); Phase 3 Health is personal tracking/awareness only (never medical advice).
8. **No Growth-Hacking Spam or Fabricated Social Proof:** Zero contact scraping, zero cold non-consensual email blasts, zero fabricated testimonials, users, or metrics.

---

## 5. Product Architecture: Dual-Surface Hub-and-Spoke UX & Core Screens

### 5.1 Dual-Surface Hub-and-Spoke Architecture

```mermaid
flowchart TB
    subgraph PUBLIC["Public Surface — aryowirastomo Personal Website (Unauthenticated)"]
        P_HOME["Home / Bio & Now (/)"]
        P_WRITE["Digital Garden & Research (/writing)"]
        P_TOOLS["Portfolio & Shipped Tools (/tools)"]
        P_DIST["Newsletter / RSS / ActivityPub (/subscribe, /rss.xml)"]
    end

    GATE{"Tier 2 HITL Publish Gate\n(1-Click Owner Approval + SHA-256 Content Hash)"}

    subgraph PRIVATE["Private Surface — Personal AI OS Workspace (Single-Owner Auth-Gated)"]
        HUB["Calm Hub: Today Cockpit (/workspace/today)\n+ Command Center (/workspace/command)"]
        CMD["Global Cmd+K Quick Capture & Assistant Bar"]

        M1["M1: AI OS Core\nOnboarding • Context Vault\nDecision Log • Memory • Skills"]
        M2["M2: Productivity\nInbox • Tasks/Projects\nHITL Time-Blocking • Rituals"]
        M3["M3: Research & Wiki\nFirecrawl/Readwise • Immutable Sources\nBriefs • LLM Wiki"]
        M4["M4: Tool Factory\nIdea Scoring • Tool Specs\nCoding Prompts • Live Tracker"]
        M5["M5: Brand & Marketing\nVoice Profile • Draft Queue\nCMS/Typefully • Experiments"]
        M6["M6: Personal Life Spokes (Phase 3)\nFinance (Read-Only) • Health & Habits\n(Privacy-Isolated / Local or ZDR)"]
    end

    CMD --> HUB
    HUB --- M1
    HUB --- M2
    HUB --- M3
    HUB --- M4
    HUB --- M5
    HUB -.-|"Feature-Flagged & Privacy-Isolated"| M6

    M3 --> M4
    M3 --> M5
    M4 --> M5
    M5 --> GATE
    M4 --> GATE
    GATE --> P_WRITE
    GATE --> P_TOOLS
    GATE --> P_DIST
```

### 5.2 Core UX Standards & Mandatory Interaction Contracts

1. **Calm Hub-and-Spoke Disclosure:** `Today Cockpit` displays *only* today's time blocks, top 3 priorities, unified inbox count, pending HITL approval count, and optional single-line Finance/Health pulse indicators. Clicking any item drills into its dedicated spoke. Unbuilt or inactive spokes stay hidden behind feature flags.
2. **Global `<3s` Capture (`Cmd+K`):** Available on every workspace route (and via PWA mobile shortcut/share sheet). Captures text or voice note immediately into the Unified Inbox without losing page context.
3. **Mandatory 4 Controls on Every AI Output:** Every generated brief, daily plan, spec, draft, or chat answer exposes:
   - **Sources** — clickable links to exact context docs, decisions, or external URLs used.
   - **Why** — skill name, version, model tier, and concise rationale.
   - **Edit** — inline edit before saving or approving (re-hashing content if under approval).
   - **Reject with Reason** — structured rejection tags (`wrong tone`, `missing context`, `factual error`, `wrong steps`, `unneeded`) feeding skill refinement.
4. **Universal UI Quality Bar:** Every screen must implement **loading, empty, error, and success/rejected states**, full keyboard navigation, WCAG AA text contrast, `prefers-reduced-motion` compliance, zero horizontal overflow on mobile (`390×844`), and clean desktop hierarchy (`1440×900`).

### 5.3 Complete Screen Inventory (Public + Private)

| # | Route Pattern | Surface | Module | Primary Purpose & Key Actions | Phase |
|---|---|---|---|---|---|
| 1 | `/` & `/about` | Public | Website | Bio, positioning, live `Now` focus (curated from priorities), featured writing & shipped tools | Phase 0 |
| 2 | `/writing` & `/writing/[slug]` | Public | Website | Published research briefs, essays & digital garden notes with citations, dates, and topic filters | Phase 0 (shell) / Phase 2 (CMS sync) |
| 3 | `/tools` & `/tools/[slug]` | Public | Website | Portfolio of shipped micro-tools, case studies, live demos, and dedicated tool launch landing pages | Phase 0 (shell) / Phase 2 (factory link) |
| 4 | `/subscribe`, `/rss.xml` & `/sitemap.xml` | Public | Website | Opt-in newsletter signup (consent + unsubscribe), RSS/Atom feed, XML sitemap, ActivityPub handle metadata | Phase 0 (RSS/sitemap) / Phase 2 (newsletter) |
| 5 | `/workspace/today` | Private | M2 / Hub | **Today Cockpit:** top 3 priorities, proposed/approved time blocks, inbox badge, pending approvals, Morning/Evening ritual triggers, Phase 3 life pulse badges | Phase 1 |
| 6 | `/workspace/command` | Private | M1 / Hub | **Command Center:** HITL Approval Queue (exact preview + hash lock), scheduled job runs, 3-failure alerts, AI spend vs `$30/mo` cap, net Hours Saved telemetry | Phase 0 (skeleton) / Phase 1 (full) |
| 7 | `/workspace/assistant` | Private | M1 | **Ask / Assistant:** context-aware chat with visible context chips, `"Remember that..."`, `"Log this decision"`, and `"Turn this into a skill"` | Phase 1 |
| 8 | `/workspace/context` | Private | M1 | Pausable 6-section Onboarding Interview, versioned Context Vault (`me`, `work`, `team`, `current-priorities`, `voice`), Markdown export, Memory viewer, Decision Log | Phase 0 |
| 9 | `/workspace/inbox` & `/workspace/plan` | Private | M2 | Unified Capture Inbox triage, Tasks & Projects (goal/next action/blocker), interactive HITL AI Time-Blocking diff view | Phase 1 |
| 10 | `/workspace/research` | Private | M3 | Research questions, Firecrawl/Readwise/RSS ingestion, immutable Source Archive, cited Research Briefs, linked LLM Wiki browser & Lint report | Phase 1 |
| 11 | `/workspace/skills` | Private | M1 / M4 | Skill library, versions, Proven Gate progress (`runs / acceptance %`), run logs, feedback diffs, schedule manager, eval scores | Phase 2 |
| 12 | `/workspace/tools` | Private | M4 | **Tool Factory:** idea scoring rubric, 1-page `tool-spec` editor, single-session task breakdown, coding-agent prompt export, lifecycle board (`idea → live → retired`) | Phase 2 |
| 13 | `/workspace/brand` | Private | M5 | Voice samples, ideation from shipped work/research, multi-channel draft editor, claim-check markers, Tier 2 publish to Public CMS & Typefully/Ghost | Phase 2 |
| 14 | `/workspace/marketing` | Private | M5 | Tool launch kits (audience/promise/proof/offer), single-variable experiment tracker, channel attribution & `keep/change/stop` log | Phase 3 |
| 15 | `/workspace/finance` | Private | M6 | *(Feature-flagged, Privacy-Isolated)* Accounts, SimpleFIN/Enable Banking/CSV sync, cash-flow & category budgets, recurring bills, anomaly review (read-only) | Phase 3 |
| 16 | `/workspace/health` | Private | M6 | *(Feature-flagged, Privacy-Isolated)* Health Auto Export & Oura/WHOOP/Garmin sync, sleep/recovery/activity trends, daily habit streaks | Phase 3 |
| 17 | `/workspace/settings` | Private | M1 / All | Connections (OAuth/API status & scopes), privacy routing (`Local` vs `ZDR Cloud`), monthly budget cap, quiet hours, feature flags, full data export & account delete | Phase 0 (core) / grows per phase |

---

## 6. Detailed Functional Requirements by Module

Priority definitions: **P0** = Must-have for launch of its target phase; **P1** = High-value within target phase; **P2** = Secondary enhancement or Phase 2–3 milestone; **P3** = Deferred / Phase 4 optional.

### 6.0 Public Surface (`aryowirastomo` Personal Website)

**Goal:** Give Aryo Wirastomo an authoritative, fast, self-owned public home that cleanly surfaces approved outputs from the private AI OS without ever exposing private data.

- **US-PUB-01:** As a visitor, I want to read Aryo's bio, current focus (`Now`), essays, and shipped tools on a fast, mobile-friendly site so I can understand his work and subscribe.
- **US-PUB-02:** As the owner, I want to publish an approved essay or tool case study from my private workspace to the public website with one deliberate approval action and zero manual redeployment.

| ID | Priority | Requirement | Acceptance Criteria |
|---|---|---|---|
| `FR-PUB-01` | P0 | **Public Home, Bio & `Now` Page (`/`):** Render owner bio, positioning, current `Now` highlights (explicitly curated public subset, never raw private `current-priorities`), featured writing, and featured tools. | Loads `<2s` LCP on mobile (`390×844`) and desktop (`1440×900`); zero private workspace data or auth tokens in HTML/JS bundle; passes keyboard & contrast checks. |
| `FR-PUB-02` | P0 | **Digital Garden & Published Research (`/writing`):** List and render published articles/research essays in clean Markdown/MDX with publication date, last-updated date, tags, reading time, and clickable source citations. | Only `public_posts` rows with `visibility = 'public'` and `published_at IS NOT NULL` (created from an approved Tier 2 `content_drafts` record with `status = 'published'`) are queryable publicly; drafts return `404`. |
| `FR-PUB-03` | P1 | **Shipped Tools Portfolio & Launch Pages (`/tools`):** Display shipped micro-tools and case studies with problem statement, live link, status badge (`live`, `beta`, `archived`), and optional dedicated launch landing copy from Module 5. | Each published tool page renders structured metadata (OpenGraph/SEO) and tracks basic privacy-respecting page views without exposing internal metrics. |
| `FR-PUB-04` | P1 | **RSS/Atom Feed, Newsletter Opt-In & Fediverse Readiness:** Expose valid `/rss.xml` for published writing; provide opt-in email subscription (explicit consent, sender identity, 1-click unsubscribe); support optional Ghost/ActivityPub syndication hook in Phase 2. | `/rss.xml` validates cleanly; newsletter subscription requires double opt-in or explicit consent checkbox and every email includes a working unsubscribe link. |
| `FR-PUB-05` | P0 | **Strict Public/Private Boundary:** Public routes must never expose private workspace routes, draft slugs, internal IDs, or private API endpoints. | Automated E2E and API auth tests verify unauthenticated requests to any `/workspace/*` or private API endpoint return `401/403` or redirect cleanly without data leakage. |

---

### 6.1 Module 1: AI OS Core & Assistant

**Goal:** Establish the sovereign personal brain—structured context, versioned memory, decision log, skill factory, HITL approvals, and Command Center telemetry.

- **US-M1-01:** As the owner, I want to complete a pausable 6-section onboarding interview and edit/export my context documents as Markdown so both my web AI OS and local coding agents share the same truth.
- **US-M1-02:** As the owner, I want to chat with an assistant that shows exactly which context docs, decisions, and sources it used, and lets me turn any successful chat workflow into a reusable, versioned skill.
- **US-M1-03:** As the owner, I want one Command Center showing every pending approval, scheduled job run, failure alert, AI dollar spend, and net hours saved.

| ID | Priority | Requirement | Acceptance Criteria |
|---|---|---|---|
| `FR-M1-01` | P0 | **Pausable 6-Section Onboarding Interview:** Step-by-step guided interview covering: (1) You → `me`, (2) Business/Work → `work`, (3) Team/Collaborators → `team`, (4) Current Quarter Priorities & Active Projects → `current-priorities`, (5) Communication Tone & Writing Samples → `voice`, (6) Help Wanted / Repeated Tasks → `skill-backlog`. Every question has a **Skip** button recording `"not provided"`. | Owner can pause/resume across sessions; skipped fields are stored as `"not provided"` and never hallucinated by agents; AI synthesizes each section into a draft document that the owner explicitly reviews before saving. |
| `FR-M1-02` | P0 | **Versioned Context Vault & Markdown Export:** Store editable Markdown context documents with full version history, `last_reviewed_at` timestamp, and stale-review badge (>90 days). Provide 1-click export downloading `me.md`, `work.md`, `team.md`, `current-priorities.md`, and `voice.md` (compatible with Claude Code / local vaults). | Editing creates a new immutable version row; rolling back to a prior version works; exported `.zip`/Markdown files match DB content byte-for-byte. |
| `FR-M1-03` | P0 | **Append-Only Decision Log:** Record decisions (`date`, `title`, `choice`, `reason`, `alternatives_rejected`, `review_date`) via UI form or `"Log this decision"` chat command. | Entries are append-only (superseded by a linked follow-up decision rather than silently overwritten); searchable by Assistant and Research modules. |
| `FR-M1-04` | P0 | **Assistant Chat (`Ask`) with Context Transparency:** Conversational assistant grounded in relevant context docs, active projects, decisions, and wiki pages using progressive disclosure (point, don't dump). Every response renders visible context/source chips and the 4 mandatory AI controls (`Sources`, `Why`, `Edit`, `Reject`). | Every answer lists exact context/source IDs injected; `"Remember that..."` creates an inspectable memory entry; zero unrequested external actions occur from chat. |
| `FR-M1-05` | P1 | **4-Tier Cognitive Memory UX & Sleep-Time Consolidation:** Separate active working context (pinned compact profile blocks) from episodic run/chat logs, bi-temporal semantic facts (`valid_from`, `valid_to`, `recorded_at`), and procedural skills. Owner can view, edit, supersede, or delete any semantic memory. Phase 2 adds a nightly consolidation job summarizing new facts and flagging contradictions. | Superseded facts retain history (`valid_to` set) while active queries return only current truth; owner deletion removes fact from future retrieval immediately; nightly summary appears in weekly review, never silently alters core identity docs without approval. |
| `FR-M1-06` | P1 | **Chat-to-Skill Builder & Proven Gate:** Allow the owner to click **"Turn this into a skill"** from any completed chat workflow to generate a structured, versioned skill (`name`, `purpose`, `inputs`, `instructions`, `allowed_tools`, `permission_tier`, `acceptance_checks`, `eval_cases`). Track manual runs, acceptance ratings, edit level (`none`/`minor`/`major`/`rejected`), and AI-proposed skill improvements (requiring owner accept/reject). | A skill is locked to **manual-only** until it passes the canonical **Proven Gate**: **≥5 clean manual runs AND ≥80% acceptance rate** (`PROPOSED`). Only proven skills expose scheduling controls. |
| `FR-M1-07` | P0 | **Centralized HITL Approval Queue:** Queue all Tier 2 and eligible Tier 3 actions with full rendered preview, structured diff (where applicable), SHA-256 `content_hash`, expiration window (default 24h), and 1-click **Approve / Edit & Re-Queue / Reject (with reason)**. | Editing payload invalidates prior hash and requires fresh approval; expired approvals are rejected automatically; executing an approved action uses an idempotency key preventing duplicate delivery. |
| `FR-M1-08` | P0 | **Command Center, Auto-Pause & Spend Telemetry:** Unified dashboard displaying pending approvals, recent & scheduled job runs (status, duration, tokens, USD cost, output link), monthly AI spend vs budget cap (default `$30/mo` `PROPOSED`), and net **Hours Saved** (baseline manual minutes minus run/review minutes). | Immediate owner alert on schedule failure #1; scheduled job auto-pauses after **3 consecutive failures** with a Command Center alert; `$3.00/day` daily soft guard and 80% (`$24/mo`) monthly soft warning fire alerts, and 100% (`$30/mo`) halts non-essential AI runs until owner overrides/increases cap. |
| `FR-M1-09` | P1 | **Full Data Sovereignty (Export & Delete):** Provide Settings controls to export all user-owned data (deterministic Markdown Mirror for context/wiki/drafts + structured JSON/CSV for tasks/decisions/finance/health) and delete individual records or purge all data. | Export completes cleanly and produces valid, readable Markdown + JSON; delete removes data from primary tables and search indices. |

---

### 6.2 Module 2: Personal Productivity & Daily Planning

**Goal:** Deliver a calm, ritual-driven daily operating system combining rapid universal capture, lightweight task/project tracking, and HITL AI time-blocking.

- **US-M2-01:** As the owner, I want to capture any task, thought, link, or voice note in under 3 seconds via `Cmd+K` or mobile PWA so nothing stays trapped in my head or browser tabs.
- **US-M2-02:** As the owner, I want an AI Daily Plan and time-blocking proposal each morning that respects my calendar and workload cap, so I approve my schedule rather than fighting an opaque auto-scheduler.
- **US-M2-03:** As the owner, I want structured Morning Briefing, Evening Shutdown, and Weekly/Monthly/Quarterly review rituals so the system compounds in usefulness without notification spam.

| ID | Priority | Requirement | Acceptance Criteria |
|---|---|---|---|
| `FR-M2-01` | P0 | **Unified Capture Inbox (`Cmd+K` + Mobile PWA):** Phase 1 ships global keyboard bar (`Cmd+K`) and responsive mobile web quick-capture accepting text and URLs into `inbox_items`; Phase 3 adds installable offline PWA queue + voice dictation (`<3s` capture). Support 1-click triage to: Task, Project, Research Question, Wiki Note, Tool Idea, or Archive. | Capture-to-saved latency `<3s` (optimistic UI); inbox count badge shown calmly on Today Cockpit; triaged items retain provenance link to original capture. |
| `FR-M2-02` | P0 | **Tasks & Projects Manager:** Lightweight project records (`name`, `goal`, `status`, `next_action`, `blocker`, `archived_at`) and tasks (`title`, `project_id`, `priority`, `estimated_minutes`, `due_date`, `status`, `source_external_id`). | Supports keyboard navigation, filtering by Today/Upcoming/Project/Blocked, and realistic daily workload total (warns when planned hours exceed configured daily capacity). |
| `FR-M2-03` | P0 | **First Core Skill — `daily-plan`:** Reads `current-priorities`, active projects, due tasks, and read-only calendar availability to propose **up to 3 top priorities**, each with a concrete outcome, time estimate, and first physical step. | Runs as Tier 1 (draft only, zero external mutations); completes in `<15s`; includes clickable links to the priorities/projects/events it read; tracks acceptance rate toward the Proven Gate. |
| `FR-M2-04` | P1 | **HITL AI Time-Blocking Proposals:** Given today's top priorities and external calendar free/busy slots, propose time blocks as an interactive schedule diff (Morgen/Sunsama pattern). Owner can adjust duration/slots and click **Approve Schedule** to save locally (Tier 1) or sync to external calendar (Tier 2 approval). | Never moves or creates external calendar events silently; rejected or modified blocks record feedback to refine future scheduling heuristics (e.g., preferred deep-work windows). |
| `FR-M2-05` | P0 | **Morning Briefing & Evening Shutdown Rituals:** Guided daily checkpoints: **Morning Briefing** aggregates today's calendar, `daily-plan` draft, inbox count, pending approvals, and (Phase 3) life pulse badges; **Evening Shutdown** logs completed vs rolled-over tasks, skills used, corrections made, and manual friction notes. | Both rituals complete in `<5 min`; non-urgent AI updates batch into Morning/Evening briefings rather than firing daytime push notifications. |
| `FR-M2-06` | P1 | **Cadence Review Loops (Weekly / Monthly / Quarterly):** Scheduled prompts for: **Weekly Audit** (score Context/Connections/Capabilities/Cadence 0–25 each + 5-question "Level-Up" automation discovery + failed runs/new memories check); **Monthly Review** (update priorities, retire unused connections/skills, run wiki lint); **Quarterly Review** (refresh all context docs & archive finished projects). | Each review generates a saved artifact/log and proposes at most 1–3 concrete actions rather than overwhelming backlogs. |
| `FR-M2-07` | P1 | **Read-Only-First Productivity Connections:** Connect external calendar (default first choice: **Google Calendar, read-only** `[DECIDE]`) and optional external task manager (Todoist / Linear / Vikunja / Sunsama `[DECIDE]`) via standardized read-only-first adapters. | Connection test returns ≥5 verified real records matching source; tokens stored encrypted server-side; external write scope requires explicit opt-in upgrade and Tier 2 HITL gating. |

---

### 6.3 Module 3: Research & Knowledge Engine

**Goal:** Turn raw web/document inputs into trustworthy, counter-argued decision briefs and a compounding, plain-text-portable **LLM Wiki**.

- **US-M3-01:** As the owner, I want to submit a research question and the decision behind it, inspect the sub-question plan, and receive a cited brief with counter-evidence and a `go / stop / test` verdict.
- **US-M3-02:** As the owner, I want every ingested article, scrape, and highlight archived immutably and woven into a linked LLM Wiki that flags stale or contradictory claims over time.

| ID | Priority | Requirement | Acceptance Criteria |
|---|---|---|---|
| `FR-M3-01` | P0 | **Structured Research Brief Workflow (`research-brief`):** Accept a question + underlying decision → decompose into sub-questions & display plan → search web & internal vault → synthesize ≥3 independent sources plus strongest counter-evidence → output structured brief (`answer`, `confidence`, `evidence`, `counter_evidence`, `unknowns`, `verdict: go/stop/test/monitor`). | Output passes Zod schema validation; brief explicitly separates verified facts from inference; every claim without a retrieved source is tagged `[ASSUMPTION]`. |
| `FR-M3-02` | P0 | **Strict Citation & Retrieval Provenance:** Attach exact source URL, title, publication date (if available), and retrieval timestamp to every factual claim. | Automated check confirms 100% of cited URLs exist in `sources` for that brief; zero fabricated links or unsupported statistics. |
| `FR-M3-03` | P0 | **Multi-Channel Source Ingestion (Firecrawl, Readwise/RSS, Upload):** Ingest web pages/PDFs/docs via server-side Firecrawl SDK (supporting 2-stage MCP-to-CSV exploration → production SDK runs, with CSV formula-injection neutralization), Readwise/Reader highlights & RSS feeds, and manual file/URL uploads. | Multi-page scrapes (`>3` pages) automatically execute as background jobs; duplicate URLs deduplicate cleanly by canonical URL + content hash; CSV exports neutralize leading `=`, `+`, `-`, `@` cells. |
| `FR-M3-04` | P1 | **Immutable Source Archive → Linked LLM Wiki:** Store raw extracted sources immutably (never overwritten). Maintain interlinked `wiki_pages` citing immutable `sources` across three core operations: **Ingest** (extract & update relevant wiki pages), **Query** (cited Q&A), and **Lint** (detect contradictions, stale claims, broken citations, and orphan pages). | Raw source content hash never mutates; wiki edits preserve revision history; Lint produces an actionable checklist of contradictions/orphans on demand and monthly. |
| `FR-M3-05` | P1 | **Phased Knowledge Retrieval:** Phase 1 uses LLM Wiki index + PostgreSQL full-text search (proven effective up to ~100–200 sources); Phase 2 activates hybrid BM25 + semantic vector (`pgvector`) + recency + bi-temporal fact recall when corpus exceeds `~200 documents` OR evals show `>10%` lexical recall misses. | Retrieval eval suite achieves ≥8/10 correct cited answers on real owner questions; search latency stays `<500ms` p95 at personal corpus scale. |
| `FR-M3-06` | P2 | **Scheduled Weekly Research Digests:** Once `research-brief` / digest skill passes the Proven Gate, run weekly topic digests on Trigger.dev Cloud with strict item cap (e.g., max 20 sources) and per-run USD cap. | Saves Tier 1 draft digest in workspace; optional email/notification delivery requires Tier 2 approval; idempotency key prevents duplicate weekly digests. |

---

### 6.4 Module 4: Tool Creation ("Tool Factory")

**Goal:** Systematically convert research insights and recurring personal friction into small, high-leverage micro-tools and reusable skills—and kill weak ideas early.

- **US-M4-01:** As the owner, I want to score tool ideas against real problems and existing alternatives so I only build tools that genuinely outperform off-the-shelf options.
- **US-M4-02:** As the owner, I want a one-page spec, single-session task list, and ready-to-paste coding-agent prompt exported for each approved tool so I can ship quickly in focused sessions.

| ID | Priority | Requirement | Acceptance Criteria |
|---|---|---|---|
| `FR-M4-01` | P1 | **Idea Capture & Justification Rubric:** Create tool ideas linked to originating Research Briefs or Inbox friction items. Score on `problem_severity`, `target_audience`, `evidence_strength`, and `effort`, plus mandatory field *"Why existing tools fall short"*. | System explicitly recommends **"Do not build"** if no clear user, task, or gap over existing tools is provided. |
| `FR-M4-02` | P1 | **One-Page Tool Spec Generator (`tool-spec`):** Generate a structured spec containing target user, problem, smallest viable version (MVP), pass/fail acceptance checks, and explicit out-of-scope list. | Spec validates against Zod schema, links to supporting research brief(s), and can be edited inline and exported as `docs/specs/<tool>.md`. |
| `FR-M4-03` | P1 | **Session-Sized Task Breakdown & Coding-Agent Prompt Export:** Split an approved spec into atomic vertical-slice tasks sized for a single coding session (`≤90 min` each) and generate a clean, copy-ready prompt referencing `docs/PRD.md`, `docs/TRD.md`, and the tool spec—compatible with the repo builder-agent delivery cadence (`grill-with-docs` → `to-spec` → `to-tickets` → `implement`/`tdd` → `code-review`, plus optional `prototype` spikes). | Exported prompt contains zero secrets, names concrete acceptance checks, requires no in-app arbitrary code execution, and keeps **Runtime Product Skills** (Postgres `skills`/`skill_versions`) strictly separate from **Repo Builder-Agent Skills** (`.agents/skills/`). |
| `FR-M4-04` | P1 | **Tool Lifecycle & Showcase Tracker:** Track every tool across `idea → spec → building → live → retired`, recording live URL, launch date, active user count (real logged data only), and user feedback notes. | Live tools can be promoted to Public Website `/tools/[slug]` via a Tier 2 HITL approval action. |
| `FR-M4-05` | P2 | **Skill-to-Micro-Tool Graduation:** Allow mature internal skills (Module 1) that demonstrate high weekly usage to be promoted into a Tool Factory idea with pre-populated problem evidence and run metrics. | Preserves link between originating `skill_id` and `tool_project_id` with zero manual copy-paste. |

---

### 6.5 Module 5: Personal Branding & Marketing

**Goal:** Turn authentic shipped work, logged decisions, and cited research into consistent public writing and disciplined, measurable tool launches—never AI slop or unapproved posts.

- **US-M5-01:** As the owner, I want drafts generated in my own voice directly from real research and shipped tools so I spend under 15 minutes editing each piece.
- **US-M5-02:** As the owner, I want every external post, website publication, or email gated behind 1-click HITL approval with exact preview and zero silent posting.
- **US-M5-03:** As the owner, I want to run one focused marketing experiment per tool with a pre-committed target metric and end date so I learn which channels actually work.

| ID | Priority | Requirement | Acceptance Criteria |
|---|---|---|---|
| `FR-M5-01` | P1 | **Grounded Ideation & Voice-Matched Drafting (`post-draft`):** Suggest content angles directly from completed Research Briefs, Decision Log entries, and Tool Factory milestones. Draft using `voice` context doc + real owner writing samples. | Every draft links to its originating real artifact (`source_id`); unverified numbers or claims are highlighted as `[NEEDS DATA]` for owner verification; zero invented clients, stories, or testimonials. |
| `FR-M5-02` | P1 | **Multi-Channel Adaptation:** Adapt one canonical piece into channel-specific variants (Public Website essay/digital garden note, X/LinkedIn/Threads/Bluesky posts, newsletter issue, short video script). | Variants respect channel length/formatting rules and stay linked to the canonical parent piece for clean status tracking. |
| `FR-M5-03` | P1 | **Tier 2 HITL Publishing Pipeline (Public CMS + Typefully/Ghost):** Enforce strict workflow `draft → review → approved (content-hash locked) → published`. Support manual copy-paste publishing immediately, 1-click approved publish to Public Website CMS (`/writing`, `/tools`), and approved API/MCP distribution via **Typefully** (social scheduling) and/or **Ghost/Email** (newsletter). | Zero content can enter `published` or trigger an external API without an explicit owner approval matching the exact SHA-256 content hash; published items store canonical `published_url`. |
| `FR-M5-04` | P2 | **Tool Launch Kit Generator (`launch-kit`):** For any `building` or `live` tool, produce structured positioning (`audience`, `promise`, `proof`, `offer`, `channel`), landing page copy, launch checklist, email drafts, and social announcement drafts. | All proof statements trace back to real tool specs, research briefs, or verified user feedback; unverified proof points are flagged `[NEEDS DATA]`. |
| `FR-M5-05` | P2 | **Single-Variable Marketing Experiments & Funnel Log:** Manage one active marketing experiment per tool at a time with pre-set `hypothesis`, `channel`, `metric`, `target_value`, and `end_date`. Record actual outcome and explicit `keep/change/stop` verdict. | System blocks starting overlapping experiments on the same tool/channel unless owner overrides; outcomes feed back into Research and Decision Log. |
| `FR-M5-06` | P0 | **Marketing Compliance & Platform Integrity:** Enforce opt-in consent tracking for email lists, valid sender identity, working unsubscribe links, and official platform APIs only. | Zero contact scraping tools permitted; email delivery blocked unless audience segment has recorded opt-in consent. |

---

### 6.6 Module 6: Personal Life Spokes — Personal Finance & Health *(Phase 3, Modular & Privacy-Isolated)*

**Goal:** Fulfill the personal-life scope of `aryowirastomo` with high-trust, privacy-isolated, toggleable spokes that feed calm awareness into the `Today Cockpit` without bloating v1 or compromising sensitive data.

- **US-M6-01:** As the owner, I want to toggle Personal Finance and Health spokes independently and guarantee that their raw records never leak into public content, web research prompts, or non-private cloud LLMs.
- **US-M6-02:** As the owner, I want automated or CSV-backed visibility into my accounts, cash flow, budgets, and recurring bills without giving any AI the ability to move money.
- **US-M6-03:** As the owner, I want my Apple Health and wearable recovery/sleep trends plus daily habits unified in one private view so I can calibrate my daily workload realistically.

| ID | Priority | Requirement | Acceptance Criteria |
|---|---|---|---|
| `FR-M6-01` | P2 | **Modular Privacy Isolation & Feature-Flag Boundary:** Finance and Health operate as independently toggleable Phase 3 spokes with dedicated data classification (`SENSITIVE_LOCAL` — mapped in `docs/TRD.md` to `local_only` default or opt-in audited `zdr_redacted`), separate route groups, and strict prompt-isolation rules. | Disabling a spoke hides its nav item, cockpit pulse, and scheduled jobs cleanly; automated tests prove Researcher and Writer agents cannot query Finance or Health tables. |
| `FR-M6-02` | P2 | **Personal Finance Ingestion (Sovereign Sync + CSV/PDF):** Support CSV/OFX/PDF statement import from day one of Phase 3, plus pluggable read-only sync adapters for **SimpleFIN Bridge** (US/Canada), **Enable Banking** (EU), **SnapTrade** (investments), or self-hosted **Actual Budget** / **Sure** APIs (`[DECIDE]`). | Imports deduplicate transactions cleanly via external transaction ID + date/amount hash; sync failures degrade gracefully to manual CSV import without breaking dashboards. |
| `FR-M6-03` | P2 | **Cash-Flow Pulse, Budgets & Anomaly Review:** Categorize transactions (AI-proposed categories queued for quick owner confirmation), track monthly category budgets, net worth trends, and recurring subscriptions, and surface calm anomaly/bill alerts in Morning Briefing or Weekly Review. | Owner can override any category with 1 click (teaching local rules); zero daytime push spam for routine transactions. |
| `FR-M6-04` | P0 (in Phase 3) | **Hard Financial Read-Only Guardrail (Tier 3 Block):** Finance spoke is **strictly read-only and analytical** in 2027. No agent or connection may initiate bank transfers, bill payments, trades, or external financial account mutations. | API layer contains zero financial write endpoints; all financial connections request read-only scopes only. |
| `FR-M6-05` | P2 | **Direct-Owned Health & Wearable Ingestion:** Designed for the 2026 wearable aggregator crackdown: support authenticated webhook ingestion from iOS **Health Auto Export** (for Apple Health), direct personal developer-app OAuth for **Oura API v2**, **WHOOP API**, and/or **Garmin Connect Personal** (`[DECIDE]`), plus manual daily check-ins. | Webhook endpoint authenticates via per-device bearer/HMAC secret header and handles idempotent upsert of daily/hourly metrics (sleep, HRV, resting HR, steps, workouts) with zero duplicate rows. |
| `FR-M6-06` | P2 | **Daily Habits & Recovery Pulse on Today Cockpit:** Track simple daily habits (streaks, target cadence) and display a compact, non-intrusive pulse summary (e.g., sleep/recovery trend + habit completion) on `Today Cockpit` to inform realistic `daily-plan` capacity. | Pulse badge takes ≤1 calm line on Today Cockpit; full charts live exclusively inside `/workspace/health`. |
| `FR-M6-07` | P0 (in Phase 3) | **Privacy-First Inference Routing & Non-Medical/Non-Advisory Boundary:** Route AI analysis over Finance and Health data by default to **local inference** (Apple MLX / Ollama) or, only if explicitly enabled by owner, **PII-redacted Zero-Data-Retention (ZDR)** cloud endpoints. Display clear non-medical / non-financial-advice informational framing. | Settings UI visibly displays active inference route (`Local Only` vs `Redacted ZDR Cloud`) on Finance/Health screens; cloud calls without ZDR + redaction consent are hard-blocked in API code. |

---

## 7. AI Autonomy, HITL Governance, Notification Hygiene & Privacy UX

### 7.1 4-Tier HITL Permission Model

Autonomy is enforced **deterministically in server API code** based on **blast radius and reversibility**—never left to prompt instructions or model self-assessed confidence.

| Tier | Classification | Allowed Actions | Enforcement & UX Behavior | Rollout |
|---|---|---|---|---|
| **Tier 0** | **Read-Only & Analysis** | Search vault/web, read context/wiki/calendar, summarize, compute analytics, score ideas | Fully autonomous; logged with tokens, cost, and sources | Phase 0+ |
| **Tier 1** | **Reversible Local Writes & Drafts** | Save drafts (daily plan, briefs, specs, posts, wiki updates, category suggestions), create local inbox/task items, log memories | Autonomous + full audit log + version history / 1-click undo; visible in review queues | Phase 0+ |
| **Tier 2** | **External Comms, Publishing & Reversible External Writes** | Publish to Public Website CMS, schedule/post via Typefully/Ghost, send email/message, create/modify external calendar event | **Mandatory 1-click HITL Approval** in Command Center with full rendered preview, SHA-256 `content_hash` lock, expiry, and idempotency key | Phase 1 (approvals UI) / Phase 2 (external writes) |
| **Tier 3** | **Irreversible, Financial, Health-Sensitive, Security & Destructive** | Spend money / financial transfers, destructive bulk deletes without backup, change auth/permissions/secrets, accept legal terms, bulk unsolicited outreach, production deploys | **Hard-blocked for all app agents in v1** (or, for future opt-in admin ops, explicit diff preview + step-up confirmation / MFA / MCP URL-mode elicitation) | Hard-blocked in 2027 v1 |

**Governance Invariants:**
- **Content-Hash Approval Lock:** Approving an action approves the exact SHA-256 hash of its payload. Any modification after approval automatically invalidates the approval and re-queues it.
- **No Silent Expiry Execution:** Expired approval tokens fail closed (`status = 'expired'`, zero delivery).
- **Dynamic Trust & Auto-Demotion:** Any safety/policy violation or **3 consecutive failures** immediately pauses the offending schedule/skill and surfaces a Command Center alert until manually inspected and re-enabled.

### 7.2 Lethal Trifecta & Untrusted-Content Isolation

Following Simon Willison's **Lethal Trifecta** rule and DeepMind's **CaMeL / Multi-CaMeL** dual-LLM separation principle, **no agent or background job may simultaneously combine (1) access to private owner data, (2) exposure to untrusted external content (web pages, emails, scraped docs), and (3) outbound communication/write capability.**

| Specialist Agent | Allowed Scope | Explicitly Forbidden |
|---|---|---|
| **Assistant** | Read private context, projects, decisions, wiki; invoke approved skills; draft local plans | Browse arbitrary open web directly in same turn with outbound send; publish/send/delete externally |
| **Researcher** | Web search, Firecrawl scraping/parsing, read public/ingested sources, save Tier 1 briefs & wiki drafts | Read private Finance/Health/Credentials; invoke any Tier 2 outbound send/publish tool |
| **Writer** | Read `voice` doc, approved briefs, decisions, shipped tool metadata; save Tier 1 content drafts | Browse open web directly; publish or send externally without Tier 2 HITL queue |
| **Reviewer** | Read draft + linked sources; flag unsupported claims (`[NEEDS DATA]`), tone drift, and policy checks | Mutate drafts directly or execute external actions |
| **FinanceAnalyst (Phase 3)** | Read Finance spoke (`finance_accounts`, `finance_transactions`) exclusively under `SENSITIVE_LOCAL` routing; produce Tier 1 cash-flow/budget/anomaly summaries | Access Health, public web, Brand/Marketing tools, or any external write/financial execution (Tier 3 hard-blocked) |
| **HealthCoach (Phase 3)** | Read Health & Habits spoke (`health_metrics`, `habits`) exclusively under `SENSITIVE_LOCAL` routing; produce Tier 1 recovery/habit summaries | Access Finance, public web, Brand/Marketing tools, external writes, or medical diagnosis |

### 7.3 Skill Lifecycle & Automation Governance

```mermaid
flowchart LR
    A["1. Manual Chat\n(Prove by hand)"] --> B["2. Turn into Skill\n(Draft v1, Manual-Only)"]
    B --> C["3. Manual Runs & Feedback\n(Rate + Edit Level + Evals)"]
    C --> D{"Proven Gate Passed?\n≥5 clean runs AND ≥80% acceptance"}
    D -- "No" --> C
    D -- "Yes" --> E["4. Proven Skill\n(Eligible for Schedule)"]
    E --> F["5. Scheduled Cadence\n(Item Cap + Cost Cap + Idempotency)"]
    F --> G{"3 Consecutive Failures?"}
    G -- "Yes" --> H["Auto-Paused +\nCommand Center Alert"]
    F --> I{"Unused ≥30 Days?"}
    I -- "Yes" --> J["Flagged for Prune"]
```

**Runtime Product Skills vs. Repo Builder-Agent Skills Boundary:**

| Dimension | Runtime Product Skills (AI OS App) | Repo Builder-Agent Skills (Dev Toolchain) |
|---|---|---|
| **Storage & Source of Truth** | Versioned in PostgreSQL (`skills` / `skill_versions`) with deterministic Markdown Mirror export (`FR-M1-06`, `FR-M1-09`) | Checked-in files under `.agents/skills/` (with `skills-lock.json`), governed in `docs/TRD.md` §6.2 & §8.3 |
| **Execution Context** | Executed inside the production AI OS web app and Trigger.dev Cloud jobs on behalf of the owner | Used exclusively by coding agents (Claude Code, Codex, Cursor) during repo design, implementation, and review—**never** executed by the runtime app |
| **Composition & Budget** | Owner-authored via Chat-to-Skill (`daily-plan`, `research-brief`, `tool-spec`, `post-draft`, `launch-kit`, etc.) | Capped at **≤20 total skills** to stay within Claude Code's 1% context-window skill-list ceiling: **TurboStarter's 8 kit skills** + **12 vetted, commit-SHA-pinned `mattpocock/skills` engineering skills** (grilling, domain modeling, spec/vertical-slice ticketing, TDD, deep-module design, two-axis review, bug diagnosis, agent-doc hygiene) |
| **Promotion & Supply-Chain Gate** | Manual-only until passing the **Proven Gate** (`≥5` clean runs AND `≥80%` acceptance); auto-paused after 3 consecutive failures; pruned if unused ≥30 days | Auto-updating plugins banned; pinned to exact upstream commit SHA (`558baad`, MIT) with manual line-by-line review of every `SKILL.md` and executable script (`docs/TRD.md` §8.3) |

> **Explicit Exclusion (`skills/in-progress/*`):** Beta/experimental skills under `mattpocock/skills`'s `skills/in-progress/*` directory (such as `ea` and `writing-*`) are **NOT installed** as repo builder skills—they are unstable beta drafts and overlap conceptually with runtime product **Module 1 (AI OS Core & Assistant)** and **Module 5 (Personal Branding & Marketing)**.

### 7.4 Notification Hygiene & Calm Tech Specification

| Urgency Tier | Examples | Delivery Channel |
|---|---|---|
| **Critical / Time-Sensitive** | Upcoming calendar event (`10–15 min`), hard budget cap reached (`100%`), schedule auto-paused after 3 failures, security/auth alert | Immediate alert banner + optional push/email (bypasses batching; respects critical-only override) |
| **Actionable Approval** | Pending Tier 2 publish/send/calendar proposal | Silent badge count on Today Cockpit & Command Center + included in next Morning/Evening Briefing (optional expiry reminder) |
| **Routine / Analytical** | Weekly research digest, nightly memory consolidation, budget category summaries, wearable trend updates, wiki lint | **Strictly batched** into Morning Briefing, Evening Shutdown, or Weekly Review. Zero real-time push notifications. |
| **No-Op Heartbeats** | Scheduled check found nothing requiring attention | Logged silently in `job_runs`; zero user interruption. |

- **Configurable Quiet Hours:** Owner defines daily quiet hours (e.g., `21:00–07:30` in owner's IANA timezone, `[DECIDE]`) during which non-security notifications are strictly held until Morning Briefing.

### 7.5 Privacy UX, Secret Hygiene & Spend Protection

- **Single-Owner Auth Lockdown:** Public registration/sign-up is disabled; owner authenticates via hardened Better Auth session (passkeys/MFA). Every database query filters by authenticated `userId` from session (never from client request body).
- **Visible Data Classification Badges:** Every document, connection, and spoke displays its classification mapped directly to `docs/TRD.md` database enums: `PUBLIC` (`public_posts.visibility = 'public'`), `PRIVATE_STANDARD` (`standard` / `zdr_redacted`), and `SENSITIVE_LOCAL` (`local_only` default; opt-in audited `zdr_redacted`), so the owner always knows whether data may reach public pages, standard cloud LLMs, or local/ZDR-only inference.
- **Zero Raw Secrets in Agent Context:** API keys and OAuth tokens are encrypted server-side and injected only at server/proxy boundaries—never rendered to the browser, never included in LLM prompts, and never committed to Git.
- **Spend Circuit Breaker (Daily & Monthly):** Default monthly hard cap **`$30/mo`** (`PROPOSED`, user-configurable in Settings), backed by a **`$3.00/day` daily soft guard** and an **80% (`$24/mo`) monthly soft warning**. Reaching 100% (`$30/mo`) hard-pauses scheduled/background AI runs until the owner explicitly raises or resets the cap.

---

## 8. Success Metrics, KPIs & Stop Rules

> **Measurement Rule:** Record actual manual baseline time *before* automating a workflow (`[NEEDS DATA]`). Never fabricate or back-calculate time saved after the fact. Success is measured by **net hours saved, decision quality, and real shipped output**—never by the number of agents or automations built.

### 8.1 Core KPIs & Targets (`PROPOSED`)

| Category | Metric | Measurement Method | Target | Checkpoint |
|---|---|---|---|---|
| **Adoption** | Active usage frequency | Distinct days owner uses Today Cockpit / Assistant / Research in rolling 14 days | **≥10 of 14 days** | End of Phase 1 (Mar 2027) |
| **AI Quality** | Skill acceptance rate | % of skill runs rated `accepted` with `none` or `minor` edits | **≥80%** | Ongoing (Phase 1+) |
| **Time Leverage** | Net hours saved per week | Logged manual baseline minus (AI run + human review/edit time) in `time_saved` | **≥2–3 hrs/week** | End of Phase 2 (Jun 2027) |
| **Context Recall** | "Ask My AI" eval score | 10 real owner work/life questions tested monthly against Assistant | **≥8 / 10 correct with citations** | Phase 1+ |
| **Evidence Integrity** | Verified citation rate | % of research brief factual claims linked to real retrieved sources | **100%** (0 fabricated sources) | Phase 1+ |
| **Reliability** | Scheduled job success rate | Successful runs / total scheduled runs over rolling 30 days | **≥95%**; **0** duplicate external sends | Phase 2+ |
| **Safety & Trust** | Unapproved external actions | Count of Tier 2/3 external writes/publishes without valid content-hash approval | **0** | Always |
| **Cost Control** | Monthly AI spend compliance | Total logged AI spend vs configured monthly cap (`$30/mo` default) | **100% within cap** | Always |
| **Research Output** | Decision-informing briefs | Cited research briefs explicitly linked to a real decision or tool idea | **≥10 briefs** | End of Phase 1 (Mar 2027) |
| **Tool Factory Output** | Shipped tools with real usage | Tools reaching `live` stage and completing main path with real users | **≥1 live tool used by ≥5 people** | End of Phase 2 (Jun 2027) |
| **Brand & Marketing** | Published pieces & experiments | Approved public pieces (`<15 min` avg edit) + completed experiments | **≥8 published pieces; ≥2 experiments** | End of Phase 3 (Sep 2027) |
| **Life Spokes Privacy** | Sensitive-domain isolation | Automated audit of Finance/Health prompt routing & cross-agent access | **0** unauthorized leaks or non-ZDR calls | Phase 3+ |

### 8.2 Stop Rules & Pruning Discipline

1. **10/14-Day Adoption Stop Rule (Hard Gate):** If the owner has not used the workspace on at least **10 of the last 14 days** by the end of Phase 1 (Mar 2027), **stop building new features immediately.** Run a friction post-mortem and either simplify the daily loop or revert to a lightweight local Markdown + Claude Code workflow.
2. **Two-Failure Gate Rule:** If any phase exit gate fails twice, pause and explicitly ask the owner whether to fix, shrink, or drop the feature.
3. **30-Day Schedule Slip Rule:** If a phase slips by more than 30 days, **cut scope** rather than letting the phase drag indefinitely. New ideas belong in `docs/backlog.md`, never injected mid-phase.
4. **30-Day Idle Job Prune Rule:** Any scheduled job or skill unused for 30 consecutive days is automatically flagged for deletion.
5. **Mandatory Nov–Dec Prune Phase:** Every surviving automation must prove net positive time saved (manual baseline > run + review + maintenance time); anything failing that test is retired before 2028.

---

## 9. Unified 2027 Roadmap & Release Gates (Phases 0–4)

> **Scheduling Assumption:** Dates below are `PROPOSED` for solo, part-time capacity (`~5 hrs/week`, `[DECIDE]`). Adjust dates once real weekly hours are measured, **never skip a phase exit gate**.

| Phase | Target Window (`PROPOSED`) | Focus & Key Deliverables | Mandatory Exit Gate (Pass/Fail) |
|---|---|---|---|
| **Phase 0: Foundation** | **Jan 2027** (Jan 1 – Jan 31) | • Scaffold TurboStarter Core Kit & single-owner auth lockdown<br>• Public Website shell (`/`, `/about`, `/writing`, `/tools`, `/rss.xml`, `/sitemap.xml`)<br>• Pausable 6-section Onboarding Interview, Context Vault & Markdown export<br>• Command Center skeleton & `$30/mo` AI spend circuit breaker<br>• Pin & security-vet 12 core `mattpocock/skills` from upstream SHA `558baad` (NOT stale fork `giantdut/mattpocock_skills`, 594 commits behind; auto-updating plugins banned; total ≤20 builder skills) + configure `docs/agents/issue-tracker.md` & `docs/agents/domain.md` (`GLOSSARY.md` + `docs/decisions.md`, keeping `CLAUDE.md` `@AGENTS.md`-only)<br>• Secrets protection, `.claude/settings.json` deny/git guardrails, staging deploy<br>• Manual 5-day Daily Plan baseline proof | 1. Lint, typecheck, unit/E2E tests & production build pass.<br>2. Unauthenticated access to `/workspace/*` blocked; agent cannot read dummy `.env.local`.<br>3. All 6 onboarding sections completed or skipped; context docs reviewed & Markdown export verified.<br>4. Manual Daily Plan timed across 5 days (`baseline` logged).<br>5. 12 vetted `mattpocock/skills` pinned to upstream SHA `558baad` (zero auto-updating plugins, ≤20 total builder skills within 1% context ceiling) and `docs/agents/{issue-tracker,domain}.md` + `GLOSSARY.md` configured. |
| **Phase 1: Daily Cockpit & Research MVP** | **Feb – Mar 2027** | • `Today Cockpit`, Unified Capture Inbox (`Cmd+K`), Tasks & Projects<br>• Morning Briefing & Evening Shutdown rituals<br>• First skill (`daily-plan`) + HITL AI Time-Blocking proposals<br>• Research module (`research-brief`, Firecrawl + Readwise/RSS ingestion, immutable Sources → Linked LLM Wiki w/ FTS + index)<br>• Assistant `Ask` with visible sources + Decision Log<br>• HITL Approval Queue + first read-only Calendar/Tasks connections | 1. **Stop Rule:** App used on **≥10 of last 14 days**.<br>2. `daily-plan` passes **Proven Gate** (≥5 clean runs, ≥80% acceptance).<br>3. ≥10 cited research briefs used in real decisions; 100% of spot-checked citations match retrieved sources.<br>4. "Ask My AI" eval scores ≥8/10 with sources.<br>5. First read-only connection returns ≥5 verified real records. |
| **Phase 2: Tool Factory, Brand/CMS & Hybrid Memory** | **Apr – Jun 2027** | • Chat-to-Skill builder ("Turn this into a skill") + Trigger.dev Cloud scheduling (3-failure auto-pause, global idempotency)<br>• Tool Factory (idea scoring rubric, `tool-spec`, session task breakdown, coding-agent prompt export, optional `prototype` spikes, live tool showcase)<br>• Personal Branding (`post-draft`, voice samples, Tier 2 HITL publishing to Public Website CMS + Typefully/Ghost)<br>• Hybrid semantic (`pgvector`) + bi-temporal memory & nightly sleep-time consolidation<br>• First scheduled digests (Morning Brief, Weekly Research Digest) + mid-year `improve-codebase-architecture` deepening pass | 1. ≥1 idea progresses from Research Brief → Spec → Live Tool used by ≥5 real users.<br>2. ≥80% of brand drafts require only minor edits (`<15 min`/piece); **0** unapproved publishes.<br>3. ≥4 consecutive scheduled runs succeed on time with laptop closed and 0 duplicates; planted-fault test triggers 3-failure auto-pause cleanly.<br>4. Net time saved ≥2–3 hrs/week verified in run log. |
| **Phase 3: Life Spokes, Marketing & Mobile PWA** | **Jul – Sep 2027** | • **Personal Finance Spoke** (privacy-isolated, read-only: SimpleFIN/Enable Banking/Actual/Sure/CSV sync, cash-flow, budgets, anomaly review)<br>• **Health & Habits Spoke** (privacy-isolated: Health Auto Export webhook + Oura/WHOOP/Garmin personal developer apps, habit streaks, calm Today pulse)<br>• Local (MLX/Ollama) / PII-redacted ZDR privacy routing enforced for Sensitive domains<br>• Marketing module (`launch-kit`, single-variable experiments, channel attribution)<br>• Mobile PWA offline capture + voice-to-inbox (`<3s`) | 1. Finance & Health spokes toggle cleanly; automated privacy audit confirms **0** cross-agent leaks and **0** non-ZDR unredacted cloud calls.<br>2. Finance confirms 0 write/transfer endpoints; Health webhook ingests ≥7 consecutive days without duplicates.<br>3. ≥8 brand pieces published + ≥2 marketing experiments completed with logged `keep/change/stop` verdicts and channel attribution.<br>4. Mobile PWA quick capture works offline and syncs on reconnect. |
| **Phase 4: Tune, Expand (Optional) & Prune** | **Oct – Dec 2027** | • Eval-driven prompt, retrieval, and model-routing optimization<br>• Full data export + disaster-recovery restore drill<br>• Commercialization/SaaS decision (enable billing & Vercel Pro *only* if selling)<br>• Optional Expo mobile / Tauri desktop / WXT browser extension / A2A `v1.0.0` bridge *only* if justified by named workflow<br>• **Nov–Dec Prune Phase:** audit ROI of every job, skill, connection, and screen; run `improve-codebase-architecture` deepening & anti-bloat pass; delete everything unused for 30 days | 1. Full export & restore drill succeeds cleanly on a fresh environment.<br>2. Commercialization & optional native-client decisions formally logged in `docs/decisions.md`.<br>3. **Prune Gate:** 100% of remaining scheduled jobs demonstrate net positive time saved and ≥95% 30-day reliability. |

> **Standardized Feature Delivery Cadence (Phases 1–4):** Every vertical-slice feature is delivered via the pinned repo builder-agent workflow (`docs/TRD.md` §9.3): `grill-with-docs` (with `domain-modeling`) → `to-spec` → `to-tickets` → `implement`/`tdd` → `code-review` (two-axis Standards + Spec), with `diagnosing-bugs` for complex regressions. Optional `prototype` spikes validate Module 4 Tool Factory ideas before full implementation, and `improve-codebase-architecture` runs during Phase 2 and Phase 4 hardening/pruning to keep modules deep and complexity low.

---

## 10. Open Owner Decisions (`[DECIDE]` / `UNSET` Register), Risks & Mitigations

### 10.1 Open Owner Decisions Register

Record resolved answers in `docs/decisions.md` before starting work that depends on them.

| ID | Decision Needed | Tag | Default Until Answered | Blocking Phase | Impact |
|---|---|---|---|---|---|
| `DEC-01` | Final public brand/app name & custom domain | `[DECIDE]` / `UNSET` | `aryowirastomo` (workspace label: `Personal AI OS`) | Phase 0 | Public Website header, SEO metadata, email sender identity, OAuth redirect URIs |
| `DEC-02` | Confirm TurboStarter Core Kit + AI Kit license access | `[DECIDE]` | Core Kit only (build chat/RAG on Core + AI SDK 7 if AI Kit unavailable) | Phase 0 | Scaffolding & chat/RAG implementation path (`docs/TRD.md`) |
| `DEC-03` | Realistic weekly build hours available in 2027 | `[DECIDE]` / `UNSET` | Assume `5 hrs/week` | Phase 0 | Calibrates Phase 0–4 target dates |
| `DEC-04` | Hosting, Managed PostgreSQL (`pgvector`), S3 Storage & Email providers | `UNSET` | Vercel (`apps/web`), managed Postgres w/ `pgvector`, S3-compatible storage, Trigger.dev Cloud; kit-supported email | Phase 0 | Infrastructure provisioning & cost baseline |
| `DEC-05` | AI provider / gateway (`LiteLLM` vs `OpenRouter` vs direct) & monthly cap | `[DECIDE]` | Gateway routing (`fast`/`smart`/`embedding`) + `$30/mo` hard cap | Phase 0 | Model routing, prompt caching & budget circuit breaker |
| `DEC-06` | Owner's canonical IANA timezone & Quiet Hours window | `UNSET` | Owner's local IANA timezone (required before enabling first schedule; never bare UTC); Quiet Hours `21:00–07:30` `PROPOSED` | Phase 0 / 1 | All Trigger.dev cron schedules, Morning/Evening briefings, Quiet Hours |
| `DEC-07` | Initial research topics & seed sources (Firecrawl/RSS/Readwise) | `UNSET` | Ask owner before seeding Phase 1 ingestion | Phase 1 | First 10 research briefs & LLM Wiki seed corpus |
| `DEC-08` | Concrete tool choices per Productivity connection bucket (Calendar, Tasks, Knowledge) | `[DECIDE]` / `UNSET` | Google Calendar (read-only) first; connect nothing else until confirmed | Phase 1 | `packages/connections` adapter build order |
| `DEC-09` | Primary Brand social channel(s) & Newsletter platform | `[DECIDE]` / `UNSET` | Draft-only + Public Website CMS first; Typefully (social) + Ghost/kit email (newsletter) `PROPOSED` | Phase 2 | Module 5 publishing adapters & channel templates |
| `DEC-10` | Personal Finance sync strategy | `[DECIDE]` / `UNSET` | CSV/PDF import first + SimpleFIN Bridge (NA) / Enable Banking (EU) or Actual Budget/Sure sync `PROPOSED` | Phase 3 | Module 6 Finance ingestion adapters & recurring `$1.50/mo` SimpleFIN fee |
| `DEC-11` | Health & Wearable data sources owned by Aryo | `[DECIDE]` / `UNSET` | Apple Health via Health Auto Export webhook + manual check-ins; add Oura/WHOOP/Garmin personal dev app if owned | Phase 3 | Module 6 Health ingestion adapters & developer-app registration |
| `DEC-12` | Local inference hardware availability (Apple MLX / Ollama) for Finance & Health | `[DECIDE]` / `UNSET` | Default `SENSITIVE_LOCAL` to local Ollama/MLX; fallback to PII-redacted ZDR cloud only with explicit opt-in | Phase 3 | Privacy architecture for Module 6 |
| `DEC-13` | Private personal tool only vs commercialize/sell micro-tools or OS later | `[DECIDE]` | Private personal use; billing off; Vercel Hobby until commercialized | Phase 4 (or earlier if selling a tool) | Vercel Hobby non-commercial fair-use compliance (must upgrade to Pro before monetizing) |
| `DEC-14` | Post-v1 native client priority (Expo mobile vs Tauri desktop vs WXT extension) | `[DECIDE]` | Stay web + PWA through Phase 3; decide in Phase 4 based on friction logs | Phase 4 | Post-2027 client investment |

### 10.2 Product, Operational & Ecosystem Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation Built into PRD |
|---|---|---|---|
| **"Everything App" Bloat & Abandonment** | High | High | Strict Hub-and-Spoke UX (`Today Cockpit` stays minimal), feature-flagged spokes, Phase 1 **10/14-day Adoption Stop Rule**, and mandatory Nov–Dec Prune phase. |
| **Prompt Injection / Data Exfiltration / Skill Supply-Chain Attack** *(OpenClaw 2026 lesson)* | Medium | Critical | API-enforced 4-tier HITL, Lethal Trifecta / CaMeL untrusted-data isolation, content-hash approval locks, zero unvetted marketplace skills, zero raw secrets in LLM context, single-owner lockdown. |
| **Third-Party Builder-Agent Skill Supply-Chain Drift** | Medium | High | Ban auto-updating skill plugins; pin checked-in `.agents/skills/` copies to exact verified upstream commit SHAs (`mattpocock/skills` `558baad`, never stale/unvetted forks) with `skills-lock.json`, enforce manual line-by-line review of every `SKILL.md` and executable script (keeping setup wizards strictly human-executed), and apply `PreToolUse` shell/git guardrails (`docs/TRD.md` §8.3–§8.4). |
| **AI Slop, Hallucinated Citations & Voice Drift** | High | High | Mandatory `Sources` + `Why` + `Edit` + `Reject` controls, 100% retrieved-URL citation verification, `[NEEDS DATA]` / `[ASSUMPTION]` tagging, real writing samples, and Proven Gate (`≥5` clean runs, `≥80%` acceptance). |
| **Vendor Lock-In & Sudden API Lockouts** *(Limitless, Granola, Wearable Aggregators)* | High | Medium | Sovereign PostgreSQL + deterministic Markdown Mirror export, immutable source archive, direct personal developer apps for Oura/WHOOP/Garmin, SimpleFIN/Enable Banking/CSV fallbacks for Finance. |
| **Sensitive Finance/Health Privacy Leakage** | Medium | Critical | Phase 3 modular isolation, `SENSITIVE_LOCAL` classification, Finance hard-blocked read-only, default local MLX/Ollama or PII-redacted ZDR cloud routing, zero cross-agent access from Researcher/Writer. |
| **Runaway AI Costs or Duplicate External Sends** | Medium | High | `$30/mo` default hard spend circuit breaker, per-run item & token limits, global idempotency keys + `deliveries` claim lock, and automatic pause after 3 consecutive failures. |
| **Solo Part-Time Burnout & Scope Creep** | High | High | Strict single-phase execution, exit gates before advancing, 30-day slip → cut-scope rule, and `docs/backlog.md` parking lot for out-of-phase ideas. |
| **Hosting ToS Violation (Vercel Hobby Commercial Clause)** | Low | Medium | Explicit gate (`DEC-13`): upgrade from Vercel Hobby to Pro (or alternative host) before promoting or monetizing any tool or subscription. |

### 10.3 Verified Sources & References

All external market and architecture claims in this PRD trace to verified sources checked `2026-12-29` (compiled in swarm research briefs `#5`, `#6`, `#21`, and repository reference docs):

- **Personal Productivity & Planning:** [Todoist AI/MCP Help](https://www.todoist.com/help/todoist/todoist-and-ai/connect-todoist-to-an-ai-assistant-xMSzFfHng), [Scalekit Todoist MCP vs API (Jul 2026)](https://www.scalekit.com/blog/todoist-mcp-vs-api), [Linear MCP Docs](https://linear.app/docs/mcp), [Vikunja v2.7.0 MCP](https://vikunja.io/changelog/vikunja-2.7.0-was-released/), [Superlist MCP](https://www.superlist.com/mcp), [Morgen](https://www.morgen.so/), [Barside Sunsama vs Motion vs Akiflow (Nov 2026)](https://www.barside.space/content/sunsama-vs-motion-vs-akiflow), [Open Sunsama MCP Guide (Dec 2026)](https://opensunsama.com/blog/best-task-managers-with-mcp), [Calm Tech Industry Analysis (Jul 2026)](https://divoom.com/en-ca/blogs/industry-trends/calm-technology-replacing-notification-heavy-smart-displays).
- **PKM, Capture & Research:** [State of Obsidian 2026](https://obsidian.md/2026/), [Logseq 2.0 DB & Markdown Mirror (May 2026)](https://discuss.logseq.com/t/whats-new-with-logseq-db-may-16th-2026/35020), [Tana MCP Safety UX (Nov 2026)](https://agentman.ai/agentskills/connections/mcp-server/tana), [Heptabase MCP Tool Reference (Dec 2026)](https://support.heptabase.com/en/articles/17060792-heptabase-mcp-tool-reference), [Readwise Reader Update (Aug 2026)](https://readwise.io/reader/update-aug2026), [Raycast Changelog](https://www.raycast.com/changelog), [Wispr Flow Statistics (Dec 2026)](https://www.wearetenet.com/blog/wispr-flow-statistics), [Meta Acquires Limitless (TechCrunch Dec 2025)](https://techcrunch.com/2025/12/05/meta-acquires-ai-device-startup-limitless/), [Granola Encrypted Local Cache (2026)](https://www.getvoibe.com/resources/granola-encrypted-notes/), [Firecrawl MCP Docs](https://docs.firecrawl.dev/mcp-server), [SciSpace Deep Research API Comparison (Oct 2026)](https://scispace.com/guides/deep-research-api-comparison), [NotebookLM API Status (Dec 2026)](https://www.notebooktools.com/blog/notebooklm-api), [Karpathy LLM Wiki Gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f).
- **Personal Finance, Health & Publishing:** [Actual Budget Releases (v26.12.0)](https://actualbudget.org/docs/releases/), [SimpleFIN Bridge](https://bridge.simplefin.org/), [Sure (`we-promise/sure`)](https://github.com/we-promise/sure), [Lunch Money v2 Docs](https://developers.lunchmoney.app/v2/docs), [Sahha Wearable Aggregator Crackdown (Dec 2026)](https://sahha.ai/blog/wearable-platforms-shut-out-aggregator-apps/), [Garmin Connect Developer Program Reopen (Dec 2026)](https://freddy.coach/articles/garmin-data-access-ai), [Apple Health Export Guides (2026)](https://www.aihealthexport.com/guides/best-apple-health-export-apps), [Ghost 6.0](https://ghost.org/changelog/6/), [Typefully MCP Server](https://support.typefully.com/en/articles/13128440-typefully-mcp-server).
- **AI OS Architecture, Standards & Security:** [MCP Specification `2026-07-28`](https://modelcontextprotocol.io/specification/2026-07-28/changelog), [A2A Protocol `v1.0.0`](https://a2a-protocol.org/latest/specification/), [Anthropic Effective Context Engineering](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents), [Anthropic Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents), [Letta Sleep-time Compute](https://www.letta.com/blog/sleep-time-compute/), [Zep/Graphiti Bi-Temporal Memory](https://arxiv.org/abs/2501.13956), [Simon Willison — The Lethal Trifecta](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/), [CaMeL (arXiv:2503.18813)](https://arxiv.org/abs/2503.18813), [Multi-CaMeL (arXiv:2610.05640)](https://arxiv.org/html/2610.05640v1), [OpenClaw Docs](https://docs.openclaw.ai), [Hermes Agent](https://github.com/nousresearch/hermes-agent), [Trigger.dev v4.5](https://trigger.dev/changelog/v4-5-0), [TurboStarter Docs](https://www.turbostarter.dev/docs/web/stack), [Vercel Fair Use Guidelines](https://vercel.com/docs/limits/fair-use-guidelines), [mattpocock/skills (MIT, commit `558baad362af1352fb24c7998d758ba15ed8d581`, 2026-12-28)](https://github.com/mattpocock/skills).
