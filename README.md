# arch-check

A Claude Code plugin that gives a developer or reviewer **fast architectural context** on a codebase area before they dive in — whether that's a PR about to be reviewed or a feature about to be implemented.

Dispatches three parallel agents, each scoped to one concern, and synthesizes their reports into a single reviewer-ready brief with a clear verdict.

## What it does

Given a PR link, commit range, or feature scope, `arch-check` runs three parallel agents:

- **Historical architecture** — runs `git log` on the affected files over the past 6 months, reads design docs (`docs/*.md`, `ADR/*.md`), and decides whether the current change/plan **aligns with, extends, or reverses** prior architectural decisions.
- **Related components & data flow** — grepts the codebase to map upstream producers, downstream consumers, **twin code sites** that should change together, and **cross-service coupling** in multi-repo workspaces.
- **Risk scan** — enumerates concrete failure modes in three time horizons: *days* (regressions likely within a week), *weeks* (next-feature-drift, forgotten sync steps), *systemic* (documentation decay, dual source of truth, stringly-typed contracts).

Output: a brief under ~400 words with a verdict of **✅ Proceed**, **⚠️ Discuss architecture first**, or **🛑 Block**, plus a suggested next step.

## Two modes

### Mode A — Pre-implementation scout

A developer is about to build or modify a feature and wants the lay of the land.

Triggers:
```
before I build X, what already exists
scout the payments area
what touches the brand profile flow
brief me on X area before I start
```

### Mode B — Pre-review brief

A reviewer (senior / CTO-level) needs architectural context on a PR *before* deciding whether a simple line-by-line review is sufficient or a deeper architectural discussion is needed.

Triggers:
```
/arch-check <PR link>
quick overview of this PR
risks before review
does this conflict with anything
is this safe to review
```

## Why it exists

Line-by-line code reviews miss **architecture-reversing changes**: a commit that silently undoes a prior unification decision, or a fix that formalizes a dual-source-of-truth that someone intentionally collapsed months ago. These only show up when you look at git history and the surrounding codebase — not the diff in isolation.

`arch-check` runs that historical and cross-component check automatically, so the reviewer walks into `/review` already knowing the architectural picture.

## Install

### As a Claude Code plugin

```
/plugin marketplace add mariusSil/arch-check-plugin
/plugin install arch-check@arch-check-plugin
```

After install, the `arch-check` skill becomes available across all your Claude Code projects.

### Manual install

```bash
git clone https://github.com/mariusSil/arch-check-plugin
cp -r arch-check-plugin/skills/arch-check ~/.claude/skills/
```

## Usage

In any Claude Code session:

```
/arch-check https://github.com/myorg/myrepo/pull/42

arch check this PR: <link>

before I refactor the auth flow, scout what's there

quick scout on the payments module
```

## Output format

```
## Arch Check — <one-line subject>

**Mode:** A | B
**Scope:** <one-line scope>

### What's happening
<2–3 plain-English sentences>

### Historical context
<prior decisions, commit SHAs, design docs — aligns / extends / reverses>

### Related components
- Data flow: <graph>
- Twin sites: <list>
- Cross-service impact: <sibling repos>
- Compatibility shims nearby: <aliases, casts>

### Risks
| Tier | Risk | Trigger | Probability |
|---|---|---|---|
| Days | ... | ... | ... |
| Weeks | ... | ... | ... |
| Systemic | ... | ... | ... |

### Verdict
✅ Proceed | ⚠️ Discuss first | 🛑 Block

### Next step
<handoff — run /review, draft a plan, raise the point>
```

## What it is not

- Not a full line-by-line review — hand off to `/review`, `/pr-deep-review`, or `/pr-review-from-link` afterwards.
- Not a bug hunter — it flags architectural risks and twin sites, not individual defects.
- Not a poster — all findings stay local in the conversation. You review first, then decide what to post.

## Constraints it respects

- Never posts findings to GitHub or any external channel automatically.
- Never checks out or switches branches in the user's active repo (uses `gh pr diff` and `git log` against paths).
- Never claims to have tested code — static analysis only.
- Stays scoped to architecture — style/formatting/naming nits belong in `/review`.

## License

MIT
