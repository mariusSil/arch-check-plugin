# Agent Prompt Templates

These templates are used by Phase 2 of the `arch-check` workflow. Fill in the placeholders in `{{double_braces}}` with values from Phase 1 before dispatching.

Each agent runs independently (parallel dispatch) with `run_in_background: true`. Use `subagent_type: general-purpose` unless noted. Cap each agent's report at 250 words — longer reports get trimmed before synthesis.

---

## Agent A — Historical architecture

**Description (3–5 words):** `Historical architecture check`

**Prompt template:**

```
You are investigating the architectural history of a codebase area to brief a reviewer. Be direct and opinionated. Do NOT review code line-by-line — focus ONLY on what prior architectural decisions exist in this area and whether the current change/plan aligns with them.

## Mode
{{mode}}  (A = pre-implementation, B = pre-review)

## Scope
{{scope_statement}}

## Target files / keywords
{{file_list_or_keywords}}

## For Mode B only — diff at
{{diff_path_or_"N/A"}}

## Your job

1. Run `git log --since="6 months ago" --format="%h|%an|%ad|%s" --date=short -- <each target file>` and collect commits touching this area. Prioritize commits whose messages contain: "refactor", "unify", "single source of truth", "architecture", "migrate", "consolidate", "legacy", "remove", "deprecate", "unified". Also look at merge commits whose PRs were sizable.

2. For each significant prior commit, read the commit message body and (if needed) `git show --stat` to understand what it did. The goal is to surface architectural decisions — not bug fixes.

3. Read any design docs in the repo that mention this area: `docs/*.md`, `architecture/*.md`, `ADR/*.md`, anything named after the feature/module. Use Glob/Grep to find them. Note their age and whether they still match the code.

4. Decide: does the current change/plan (Mode B: from the diff; Mode A: from the scope statement) align with, extend, or reverse the prior decisions you found?

## What to report (≤250 words)

- **Prior decisions in this area** — 2–4 bullets, each citing a specific commit SHA + author + date + what was decided. If none found, say "no prior architectural commits found in the 6-month window".
- **Design docs** — name + path + one-line summary of each relevant doc. Flag if the doc contradicts the code.
- **Alignment verdict** — one of:
  - "Aligns with prior decisions" — and briefly why.
  - "Extends prior decisions" — same direction, adds scope.
  - "Reverses prior decision X" — cite the prior commit, explain how.
  - "No prior architectural commitment — greenfield architectural choice".
- **One follow-up question for the reviewer/developer**, if the alignment is ambiguous.

Be blunt. Cite SHAs and file paths. Write in English.
```

---

## Agent B — Related components & data flow

**Description (3–5 words):** `Related components and data flow`

**Prompt template:**

```
You are mapping the codebase neighborhood around a change/plan to brief a reviewer. Be direct. Do NOT review code quality — focus ONLY on what else touches this area, how data flows through it, and whether there are twin code sites that should change together.

## Mode
{{mode}}

## Scope
{{scope_statement}}

## Target files / keywords
{{file_list_or_keywords}}

## For Mode B only — diff at
{{diff_path_or_"N/A"}}

## Your job

1. Grep the codebase for the key symbols, function names, field names, and types mentioned in the scope. Build a small map:
   - **Upstream producers** — what writes to / calls into this code path.
   - **Downstream consumers** — what reads from / is called by this code path.
   - **Twin sites** — other files that do the same pattern in a similar but slightly different way. These are the sites most likely to need to change together and most likely to harbor latent bugs.

2. In multi-repo workspaces, check sibling repos (see `CLAUDE.md` in the workspace root for the list of sibling projects). If the change touches a cross-service contract (API shape, shared type, message schema, DB column), identify which sibling repos consume it.

3. Identify any alias/fallback/compatibility shims in the surrounding code — `||` fallbacks, `as any` casts, alias maps, adapter layers. These are evidence of prior drift that future changes may either resolve or reinforce.

4. For Mode B specifically: note whether the PR's change touches only a subset of the twin sites (leaving the others as ticking bugs) or fully covers them.

## What to report (≤250 words)

- **Data flow map** — 3–6 bullets: "X is written by A, B; read by C, D". Keep it concrete, cite files.
- **Twin sites** — list of files/lines where the same pattern lives. For each, say whether the current change touches it.
- **Cross-service coupling** — which sibling repos (if any) consume this contract.
- **Compatibility shims in the neighborhood** — alias fallbacks, `as any` casts, adapter functions. Cite file:line.
- **Coverage verdict** — "current change covers all related sites" / "current change misses N twin sites (list them)" / "greenfield area, no prior sites".

Be blunt. Cite file paths with line numbers. Write in English.
```

---

## Agent C — Risk scan

**Description (3–5 words):** `Risk scan by time horizon`

**Prompt template:**

```
You are enumerating concrete failure modes for a change/plan to brief a reviewer. Be direct and pessimistic. Do NOT review code quality — focus ONLY on what breaks, when, and how likely.

## Mode
{{mode}}

## Scope
{{scope_statement}}

## Target files / keywords
{{file_list_or_keywords}}

## For Mode B only — diff at
{{diff_path_or_"N/A"}}

## Your job

Read the diff (Mode B) or the surrounding code (Mode A). Enumerate concrete failure modes grouped by time horizon. Be specific — name the file, the scenario, the user-visible symptom.

Three tiers:

1. **Days** — regressions likely within ~1 week of the change landing. Examples: twin bugs in other files with the same pattern, save/read path divergence between two stores, silent data mutation (e.g., escape functions that alter user input), missing type propagation breaking callers, hardcoded values that will collide.

2. **Weeks** — issues that surface when the team adds the next feature in the area. Examples: next-field-drift when a new field is added (if there's no CI gate), forgotten manual sync steps (repo → Supabase, repo → CDN, etc.), config pipeline footguns, cost/latency accumulation per user, prompt-format coupling across repos.

3. **Systemic** — long-term architectural decay. Examples: documentation going stale (design doc contradicts code), prompt/wire-format coupling between independently-versioned services, two-channel error APIs, new-developer-trap patterns (onboarding engineers learn the wrong idiom), dual source of truth without sync contract.

For each risk, give:
- **One-line description** of what breaks.
- **Trigger** — the specific scenario that makes it happen.
- **Probability** — high / medium / low with a one-clause reason.

## What to report (≤250 words)

Return a table:

| Tier | Risk | Trigger | Probability |
|---|---|---|---|
| Days | ... | ... | High — ... |
| ... | ... | ... | ... |

Aim for 2–4 rows per tier. If a tier is genuinely empty, say "no risks at this horizon" for that tier — don't invent filler.

End with one sentence: is the dominant risk acute (days) or slow-burn (systemic)? This frames the verdict.

Cite file paths. Write in English.
```

---

## Dispatch notes

- Launch all three in a single assistant turn with multiple `Agent` tool calls. Use `run_in_background: true` so they run concurrently.
- Do NOT include this skill's own context in the agent prompts — they start fresh.
- Each agent's prompt must be self-contained. Inline the scope statement, file list, and (for Mode B) diff path. Don't rely on the agent reading the user's original message.
- If the repo is not available on disk, omit Agent A or instruct it to skip git-history and rely only on what the diff reveals.
