# Output Template

Used by Phase 3 of `arch-check` to synthesize the three agent reports into a single reviewer-ready brief.

Keep the entire output under ~400 words. Reviewers should absorb it in under 2 minutes.

---

## Template

```markdown
## Arch Check — {{one_line_subject}}

**Mode:** {{A_pre_implementation | B_pre_review}}
**Scope:** {{scope_statement_in_one_line}}

### What's happening
{{2–3 plain-English sentences. No jargon. For Mode A, restate the planned work and the area. For Mode B, restate the PR's intent and the core mechanism.}}

### Historical context
{{One paragraph from Agent A. Name prior decisions in this area (commit SHAs + authors + dates). State clearly whether the current change/plan aligns, extends, or reverses them. Cite design docs if relevant. If no prior architectural commits exist, say so explicitly.}}

### Related components
- **Data flow:** {{3–5 bullets from Agent B describing the upstream/downstream graph}}
- **Twin sites:** {{list of other files with the same pattern. Mark each as "covered by this change" or "missed — latent bug risk".}}
- **Cross-service impact:** {{sibling repos that consume this contract, or "none — change is local to this repo"}}
- **Compatibility shims nearby:** {{alias fallbacks, `as any` casts, adapter functions with file:line. Omit section if none found.}}

### Risks

| Tier | Risk | Trigger | Probability |
|---|---|---|---|
| Days | {{one-line risk}} | {{specific scenario}} | {{High/Med/Low — one-clause reason}} |
| Weeks | ... | ... | ... |
| Systemic | ... | ... | ... |

*Dominant risk:* {{one sentence — acute (days) or slow-burn (systemic)?}}

### Verdict

{{choose one and adapt:}}

✅ **Proceed** — {{reason in one sentence}}. {{Mode A: "Safe to start implementing." | Mode B: "Run `/review` for line-by-line."}}

⚠️ **Discuss architecture first** — {{the single most important architectural point in one sentence}}. Recommended: {{who should weigh in, if known}}. {{Mode A: "Align on approach, then implement." | Mode B: "Raise the point before line-by-line review."}}

🛑 **Block** — {{what prior decision this reverses or what serious drift it locks in}}. {{Recommended reshape in one sentence.}} {{Mode A: "Don't start until reshape is agreed." | Mode B: "Don't merge as-is — request reshape."}}

### Next step
{{offer the natural follow-up:
  - Mode A + Proceed: "Ready to start implementing, or want me to draft a plan first?"
  - Mode A + Discuss/Block: "Want me to write up the architectural concern as a short doc for the team?"
  - Mode B + Proceed: "Run `/review` to continue with line-by-line."
  - Mode B + Discuss/Block: "Want me to draft the architectural comment for the PR?"}}
```

---

## Formatting rules

- **Plain language in "What's happening".** Write it for a non-technical stakeholder. Acronyms only if essential and expanded inline the first time.
- **Citations everywhere else.** Every factual claim about the codebase should cite a file path, a commit SHA, or a grep hit. No hand-waving.
- **Keep the table tight.** 2–4 rows per tier. If a tier has no risks, write "no risks at this horizon" instead of padding.
- **One verdict only.** Never hedge with two options. The whole point of arch-check is to pick a lane.
- **End with a question.** The "Next step" section is a handoff — make the user's choice obvious.
- **No emoji in section headers** other than the verdict bullets (✅ ⚠️ 🛑). Keep the brief scannable, not decorated.

## What to cut if you're over 400 words

Priority order for trimming:
1. Drop the "Compatibility shims nearby" section if it's short and not relevant to the verdict.
2. Drop risk-table rows with Low probability unless they illustrate a systemic pattern.
3. Shorten the Historical context paragraph — keep only the alignment verdict and the single strongest citation.
4. Never cut the Verdict or Next step.
