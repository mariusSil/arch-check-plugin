---
name: arch-check
description: Fast architectural scout that briefs a developer or reviewer on the codebase context around a change or planned feature BEFORE they dive in. Dispatches parallel agents to map related components and data flow, check whether the change aligns with or reverses prior architectural decisions (via git history and design docs), identify twin bugs or cross-service coupling, and enumerate risks in three tiers (days / weeks / systemic). Produces a brief, reviewer-ready summary with a verdict — proceed with standard review/implementation, or surface for architectural discussion. Use in two scenarios - (1) PRE-IMPLEMENTATION - developer is about to build or modify a feature and wants to understand existing architecture, related files, prior decisions, and risks before writing code, and (2) PRE-REVIEW - reviewer (especially senior/CTO-level) wants architectural context on a PR before deciding whether a line-by-line review is sufficient or a deeper architectural discussion is needed. Triggers on the `/arch-check` slash command, on pasted PR links with phrases like "arch check", "quick scout", "architectural overview", "risks before review", "is this safe to review", "what else does this touch", "does this conflict with anything", and on pre-implementation phrases like "before I build X", "scout this feature area", "what touches this code", "brief me on X area before I start", "architectural context on X".
---

# Arch Check

Rapidly scout a codebase area for architectural context BEFORE a developer writes code or a reviewer reviews a PR. The goal is to surface prior architectural decisions, related components, cross-service impact, twin bugs, and risks — so the developer picks the right implementation approach, and the reviewer knows whether a normal line-by-line review is sufficient or an architectural discussion is needed first.

This skill is a pre-flight pass, not a full code review. It hands off to `/review`, `/pr-deep-review`, or implementation work once the architecture is understood.

## When to Use

Use this skill in either of two modes:

**Mode A — Pre-implementation scout.** A developer is about to build or modify a feature and wants the lay of the land. Triggers: "before I build X, what already exists", "scout the Y area", "what touches the Z flow", "brief me on the payments code before I start", "any prior decisions on how we do Q".

**Mode B — Pre-review brief.** A reviewer (often senior / CTO-level) needs architectural context on a PR before deciding whether a simple line-review is enough or a deeper conversation is needed. Triggers: a pasted PR link + phrases like "arch check", "quick overview", "risks before review", "what else does this touch", "is this safe to review", "does this conflict with anything".

Do NOT use for:
- Explaining a single commit in isolation (use `commit-explainer`).
- Full line-by-line PR review (use `/review`, `/pr-deep-review`, `/pr-review-from-link`).
- Posting findings to GitHub (arch-check stays local — the user reviews first).

## Workflow

### Phase 1 — Determine mode and collect input

Decide from the user's message whether this is Mode A (pre-implementation) or Mode B (pre-review).

**Mode A (pre-implementation) input:**
1. Read the user's description of the feature area or planned change. If the scope is unclear, ask one targeted question — e.g. "Which files or modules do you expect to touch?" or "Is this a new feature or a modification of existing behavior?" — but prefer to proceed with a reasonable guess if the signal is strong enough.
2. Identify the seed files, modules, or keywords that define the area. These feed the agents.
3. Confirm the repo: operate on the current working directory's git repo. If the user mentions a different repo in the workspace, `cd` into it.

**Mode B (pre-review) input:**
1. Parse the PR URL, PR number, or commit reference.
2. Fetch metadata: `gh pr view <N> --repo <owner/repo> --json title,body,author,additions,deletions,changedFiles,baseRefName,headRefName,commits`
3. Fetch the diff: `gh pr diff <N> --repo <owner/repo> > /tmp/arch-check-diff.txt`
4. Identify the repo on disk. If the PR's repo is a subdirectory of the current workspace or a sibling, `cd` into it so git-log queries work. If the repo is not locally available, note this as a limitation and proceed — Agent A will skip git history.

In either mode, produce a one-line scope statement under 60 words — it feeds every agent prompt. Examples:
- Mode A: "Developer wants to add a new social platform (Threads) to the brand social_links memory flow. Affected keywords: `social_links`, `brand_profile`, `REMEMBER`, `user_memory_fields`."
- Mode B: "PR #320 pre-renders `<REMEMBER>` tags in Laravel for 9 deterministic brand profile fields, pushing them to user_memory. Changed files: `AIAgentApiService.php`, `BrandMemoryService.php`."

### Phase 2 — Dispatch three parallel agents

Launch all three agents in a single assistant turn (parallel tool calls) with `run_in_background: true`. Each agent is scoped to one concern to keep their context tight.

Load `references/agent-prompts.md` for the full prompt templates. Each prompt must be self-contained — include the mode (A or B), the scope statement, the list of files or keywords, and (for Mode B) the diff path `/tmp/arch-check-diff.txt`.

- **Agent A — Historical architecture.** Runs `git log` on the affected files/keywords over the past 6 months. Looks for prior commits with messages mentioning "refactor", "unify", "single source of truth", "architecture", "migrate", "consolidate", "legacy". Reads any design docs in the repo (`docs/*.md`, `ADR/*.md`, `architecture/*.md`). Reports: what architectural decisions already exist in this area, who made them, when, and whether the current change (Mode B) or planned work (Mode A) aligns with or conflicts with those decisions.
- **Agent B — Related components & data flow.** Greps the codebase for the patterns/functions/types/field names defined by the scope. Maps upstream producers and downstream consumers. Identifies twin code sites (same pattern elsewhere that would need to change together) and cross-service coupling (in multi-repo workspaces, mentions which sibling repos also consume the contract). Reports: a short graph of "X is touched by A, B, C; X consumes Y, Z; twin sites at P, Q".
- **Agent C — Risk scan.** Enumerates concrete failure modes in three tiers: *days* (regressions likely within a week — twin bugs, save/read divergence, silent data mutation, missing type propagation), *weeks* (next-field-drift, manual-sync forgotten, config pipeline footguns, cost/latency accumulation), *systemic* (documentation going stale, prompt-format coupling, two-channel error APIs, new-developer-trap patterns, dual source of truth). For Mode A, frames as "if you implement naively, here is what you will break"; for Mode B, frames as "if this merges, here is what breaks".

Each agent returns ≤250 words with file-path/line-number citations. Trim before synthesizing if an agent overshoots.

### Phase 3 — Synthesize & verdict

Load `references/output-template.md` for the exact format. Keep the final synthesized brief under ~400 words. Include:

1. **What's happening** — 2–3 plain-English sentences (no jargon). For Mode A, restate the planned work and the area; for Mode B, restate the PR's intent.
2. **Historical context** — one paragraph from Agent A: prior decisions in this area, whether the current plan/PR aligns or diverges. Cite commits and docs.
3. **Related components** — short list from Agent B: other files/services/flows that touch this area, twin sites, cross-service consumers.
4. **Risks** — 3-tier table from Agent C (days / weeks / systemic), 2–4 rows per tier.
5. **Verdict** — one of:
   - ✅ **Proceed** — no architectural concerns. Mode A: start implementing; Mode B: run `/review`.
   - ⚠️ **Discuss architecture first** — there is an architectural implication worth surfacing. Name who should weigh in when possible (e.g. "author of commit X", "owner of `docs/Y.md`").
   - 🛑 **Block** — current plan/PR reverses a prior documented decision or locks in serious drift. Recommend reshaping before proceeding.

After the verdict, offer the natural next step: Mode A → "Start implementing with the constraints above, or I can draft a plan", Mode B → "Run `/review` for line-by-line, or raise the architectural point first".

## Constraints

- **Never post findings to the PR or any external channel.** Arch-check is local-only. If the user explicitly asks to post, confirm scope and use `gh pr comment`.
- **Never check out or switch branches** in the user's active working repo. Use `gh pr diff` plus `git log` against paths. If deeper inspection requires the branch, use a git worktree.
- **Do not claim to have tested code.** Arch-check reads static state only — diffs, git history, design docs, grep results.
- **Stay scoped to architecture.** Style nits, formatting, and variable naming belong in `/review`, not here.
- **Keep the synthesized brief short.** Reviewers should absorb it in under 2 minutes. If an agent report is over 250 words, trim before including.
- **Do not implement.** Arch-check produces understanding, not code. If the user wants to proceed, hand off to implementation tooling or `/review`.

## Bundled Resources

- `references/agent-prompts.md` — Full prompt templates for Agents A, B, C. Load before Phase 2.
- `references/output-template.md` — Exact format for the synthesized brief in Phase 3. Load before Phase 3.
