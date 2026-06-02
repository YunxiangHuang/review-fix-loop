# review-fix-loop

An agent-team **code review + iterative fix loop** skill for Claude Code (skill name: `auto-review`).

It auto-detects the language of your diff, fans out to several **independent** reviewers in parallel, then funnels every finding — correctness bug or simplification — through a single **validate → evaluate → apply** gate. It repeats for up to 5 rounds until the diff is clean.

## Why

A single reviewer has blind spots. This skill combines cross-model and cross-method perspectives, then refuses to apply anything that hasn't been independently confirmed and judged worth the risk. Bug fixes and simplifications get the *same* scrutiny — no change is applied on a hunch, and nothing is committed without your confirmation.

## How it works

```
for round in 1..5:
  Step 1  Parallel reviewer fan-out
    1a  <lang>-reviewer agent      → correctness + domain review   (Agent)
    1b  Codex reviewer             → cross-model correctness        (Skill)
    1c  built-in code-review       → effort-tuned correctness pass  (Skill; effort = diff complexity)
    1d  code-simplifier agent      → simplification (REPORT-only)   (Agent)
    1e  merge + dedup + tag findings
  Step 2  review-fixer   → validate each finding against the real code, propose minimal fix plans
  Step 3  fix-eval       → judge feasibility / ROI (simplifications must clear a higher bar)
  Step 4  apply APPROVED changes, then run the project's build + tests
  → re-review the now-changed code in the next round
```

**Stop conditions** (any one): no correctness issue ≥ MEDIUM and no worthwhile simplification; all findings dismissed/rejected with reasoning; no progress across 2 rounds; or 5 rounds completed.

## Key design decisions

- **Naming resilience** — reviewer/simplifier agents and the Codex skill live in plugins whose namespace prefix changes between releases (`everything-claude-code:` → `ecc:` → next). The skill **never hardcodes the prefix**; it resolves names at runtime from the harness's live catalog. The contract is *"I need an agent that reviews Go"*, not a literal vendor name.
- **Agent vs. skill discipline** — a `*-reviewer` **agent** (structured findings returned to the caller) is never substituted by a similarly-named `*-review` **skill** (runs its own workflow, may edit code). They differ by two letters and are completely different contracts.
- **Simplification is report-only** — the simplifier reports opportunities; it does not edit. Suggestions pass through the same validate → evaluate → apply gates as correctness fixes, so they get *more* scrutiny than working code deserves, not less.
- **Honest escalation** — if the primary language reviewer agent is missing, the pipeline pauses and surfaces the options instead of silently degrading to a generic reviewer. Uncertain findings escalate to you rather than being force-applied.
- **No silent commits** — fixes are applied to the working tree; the commit happens only after you review and explicitly confirm.

## Installation

Copy the skill into your Claude Code skills directory (the folder name must stay `auto-review` so it matches the skill's `name:`):

```bash
git clone git@github.com:YunxiangHuang/review-fix-loop.git
cp -r review-fix-loop/auto-review ~/.claude/skills/
```

## Usage

```
/auto-review
```

Optional `$ARGUMENTS`, in any order:

- **File paths** — scope the review to specific files. Omit to review all changes against the base branch.
- **Effort token** — `low | medium | high | xhigh | max` to override the complexity-based auto-selection. Omit to let the diff's complexity choose.

```
/auto-review src/auth/ high
```

## Dependencies

Works best with a plugin that provides language `*-reviewer` agents and a `code-simplifier` agent (e.g. the `ecc` plugin), plus an optional Codex review skill. All reviewers except the primary language reviewer are **additive** — missing ones are logged and skipped. The built-in `code-review` skill ships with Claude Code and is always available.
