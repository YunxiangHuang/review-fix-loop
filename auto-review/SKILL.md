---
name: auto-review
description: Agent-team code review with iterative fix loop. Auto-detects language, fans out to parallel reviewers (language-specific agent, Codex, the built-in effort-tuned code-review, and a simplification reviewer), then validates and evaluates every finding before applying. Use when code changes need review, after completing a feature, or before committing/creating PRs. Also triggers on /auto-review.
---

# Auto Review — Agent Team

Multi-agent review-fix pipeline for code changes. Auto-detects language, fans out to several independent reviewers, then funnels every finding — correctness bug or simplification — through one validate → evaluate → apply gate.

## Arguments

- `$ARGUMENTS` — optional. Two things can be passed, in any order:
  - **File paths** to scope the review. If none given, review all changes against the base branch.
  - **An explicit review effort** token (`low` | `medium` | `high` | `xhigh` | `max`) to override the complexity-based auto-selection in Step 1c. If omitted, effort is chosen from the diff's complexity (see *Complexity → effort*).

## Agent Team

Independent roles collaborate in a pipeline. Each role MUST be dispatched as a separate subagent via the Agent tool (except the skill-based reviewers, which run via the Skill tool) — this keeps perspectives independent and prevents context pollution between roles.

| Role | Responsibility | How to dispatch |
|------|---------------|-----------------|
| **lang-reviewer** | Correctness + domain review of the diff (Codex) | `Agent(subagent_type: "<NS>:<language>-reviewer")` — see *Naming resilience* |
| **codex-reviewer** | Correctness review from a different model (Codex) | `Skill(skill: "<codex-ns>:review")` — see *Naming resilience* |
| **builtin-code-review** | Effort-tuned runtime-correctness pass | `Skill(skill: "code-review")` — Codex **built-in**, no namespace; effort chosen by complexity |
| **simplification-reviewer** | Report simplification / maintainability opportunities (REPORT-only) | `Agent(subagent_type: "<NS>:code-simplifier")` — see *Naming resilience* |
| **review-fixer** | Validate findings, propose fix plans | `Agent(subagent_type: "general-purpose")` |
| **fix-eval** | Evaluate fix proposals for feasibility and ROI | `Agent(subagent_type: "general-purpose")` |

There is no longer a standalone "simplifier" step at the end of the loop. Simplification is now one of the Step 1 reviewers, and its suggestions pass through the same validate → evaluate → apply gates as correctness fixes. See *Why simplification moved into Step 1*.

## Naming resilience (read before any dispatch)

The reviewer agents (`<language>-reviewer`, `code-simplifier`) and the Codex review skill live in plugins whose namespace prefix can change between releases (`everything-Codex:` → `ecc:` → possibly something else next). **Never hardcode the prefix.** Resolve names at runtime from the catalogs the harness shows you each turn.

The built-in `code-review` skill (Step 1c) is exempt — it ships with Codex itself, so its name is a stable contract and needs no resolution. (Note: `code-review` still answers to the old alias `simplify`, but **invoke it by its canonical name `code-review`** — the alias now points at a correctness reviewer, not the removed cleanup-and-fix behavior, and using the old name invites confusion about what it does.)

### Resolution procedure

Before dispatching any plugin-namespaced agent or skill, run this lookup against the **currently available** catalogs in your context. These catalogs are whatever description of available subagents and skills your runtime gives you for this turn — in Codex today they typically appear inside `<system-reminder>` blocks (look for sections describing `subagent_type` values or "available skills"), but the same principle applies if they are surfaced differently in a future harness version. Don't pattern-match on the wrapper; pattern-match on the **content** (agent/skill names you can dispatch).

1. **Language reviewer agent** — this is an **Agent lookup**, not a Skill lookup. Search **only** the `subagent_type` catalog (the list of agents dispatchable via the Agent tool). Look for either:
   - a bare name exactly equal to `<language>-reviewer` (no prefix → a local user agent in `~/.Codex/agents/`), or
   - any namespaced name of the form `<prefix>:<language>-reviewer` (suffix is literally `-reviewer`, not `-review`).

   **Prefer the local (bare) match if it exists.** Rationale: local agents are usually tuned to this user's repo conventions and don't drift with plugin releases. The trade-off is that a plugin-provided reviewer (e.g. `ecc:go-reviewer`) is often more carefully maintained for general use. If both exist and you suspect the plugin version is materially more specialized, you may pick it — but in that case **emit a single trace line before dispatching** so the user can override: `> Using <chosen> over <other>: reason …`.

   **Do NOT substitute a similarly-named skill for a missing agent.** Plugins often ship both an agent (`ecc:go-reviewer`) **and** a skill (`ecc:go-review`) — they share a stem but differ by two letters in the suffix, and they are completely different things:

   | | Agent (`*-reviewer`) | Skill (`*-review`) |
   |---|---|---|
   | Dispatch tool | `Agent(subagent_type: ...)` | `Skill(skill: ...)` |
   | Output contract | Structured issue list returned to caller | Runbook execution, side effects, free-form trace |
   | Caller control | Full control over prompt, isolation, cost | Skill runs its own workflow, may invoke its own agents |
   | Used in this pipeline as | The reviewer in Step 1a ✓ | NOT a reviewer substitute ✗ |

   If the agent is absent from the `subagent_type` catalog, go directly to the **Fallback ladder** below. Do not jump to the skills catalog looking for a similar name — that detour costs a wasted skill load and ends up at the same fallback anyway, just via a more expensive path.

2. **Codex review skill** — this **is** a Skill lookup (Codex is genuinely exposed as a skill, not an agent). Search available skills for one whose name has the **exact suffix `:review`** (i.e. ends with `:review`, not `:code-review` or `:review-pr`) **AND** whose description mentions Codex (e.g. "Run a Codex code review…"). Both conditions must hold; matching on the suffix alone will collide with `ecc:code-review`, `ecc:review-pr`, etc.

3. **Simplification reviewer agent** — like the language reviewer, this is an **Agent lookup**. Search the `subagent_type` catalog for either a bare `code-simplifier` (local agent — prefer it) or a namespaced `<prefix>:code-simplifier`. Confirm it's an **agent**, not a skill. If absent, the simplification lens is optional and additive — log it and continue without it (no escalation; correctness review still runs). Do not substitute the `ecc:refactor-clean` / `ecc:code-simplify` *skills* for the missing agent — those run their own workflows and may edit code, which breaks the report-only contract this pipeline needs (see Step 1d).

The current namespace happens to be `ecc:` for the reviewer/simplifier agents and `codex:` for the Codex skill — but **never assume**. Always verify against the catalog before dispatch, even if the names look unchanged from a previous run.

Record the resolved fully-qualified names once at the start of Step 1 and reuse them across the entire loop. Do not re-resolve every round — the catalog is stable within a session.

### Missing dependency definitions

"Missing" has a precise meaning here: **the agent name is not in the `subagent_type` catalog you can dispatch via the Agent tool, in this turn**. It does NOT mean "no similar-sounding thing exists anywhere in the harness." Specifically, finding a plugin's review **skill** (e.g. `ecc:go-review`, suffix `-review`) does NOT count as finding the reviewer agent — those are different contracts (see agent-vs-skill table above). For ecc-shaped plugins where the skill is a thin wrapper around the agent, loading the skill in agent-missing environments hits the same gap and wastes a skill load.

### Escalation: missing primary reviewer (do this before any fallback)

If the language-specific reviewer agent **and** a generic `*:code-reviewer` are both absent from the `subagent_type` catalog, **do not silently descend to `general-purpose`**. The plugin reviewer carries domain knowledge (Go concurrency idioms, TS narrowing, Rust ownership, error-wrapping pitfalls, etc.) that `general-purpose` can't replicate from a prompt template alone. A mechanical fallback hands the user a substantively lower-quality review without flagging it.

(This escalation is only for the **primary language reviewer** in Step 1a. The Codex reviewer, the built-in `code-review`, and the simplification reviewer are all additive — their absence is logged and the pipeline continues. Only the primary correctness lens going missing is worth pausing for.)

Pause the pipeline and surface the situation. Emit something close to this (adapt the wording, keep the substance):

```
> ⚠ Primary reviewer agent not exposed in this session
>
> Looked for: <prefix>:<lang>-reviewer  /  local <lang>-reviewer  /  <prefix>:code-reviewer
> All absent from the subagent_type catalog.
>
> Likely causes:
>   1. Plugin (e.g. ecc) is installed but its agents aren't loaded into this session's
>      catalog — could be a user/project scope mismatch, or the plugin manifest doesn't
>      register agents in this context.
>   2. /auto-review is running inside a nested skill context that hides plugin agents.
>   3. The plugin's `<lang>-review` skill is exposed but it's a thin wrapper around the
>      missing agent — loading it would hit the same gap and waste a skill load.
>
> Options:
>   [A] Pause — let me check the plugin config / restart in project root and retry
>   [B] Continue with general-purpose + reviewer template
>       (NOTE: review quality WILL be materially lower than a normal run)
>   [C] Skip this round of review entirely
>
> Which? (default: A — silent degradation is the wrong default)
```

Wait for the user's choice. Only on **[B]** descend the fallback ladder below. On **[A]** or **[C]**, stop the pipeline gracefully and report what was/wasn't done.

This escalation is a one-shot per session — once the user picks [B] and accepts the degradation, subsequent rounds may keep using the fallback without re-asking. But the first time it happens, the user must see it.

### Fallback ladder (only enter after [B] in the escalation above)

- **Language-specific reviewer agent missing**, user accepted [B] → fall back to `Agent(subagent_type: "general-purpose")` using the prompt template below. Emit a one-line trace before dispatch: `> Reviewer fallback: no <lang>-reviewer agent; using general-purpose with reviewer template (user approved degradation)`.
- **Codex skill missing** → log it and continue. Codex is additive.
- **Built-in `code-review` unavailable** (shouldn't happen — it's built in) → log it and continue with the agent reviewers.
- **`code-simplifier` agent missing** → log it and continue without the simplification lens. Additive; never blocks.

#### Generic-reviewer prompt template (use only on fallback)

When falling back to `general-purpose`, the agent has no built-in reviewer behavior, so pass these constraints explicitly:

```
You are acting as a <language> code reviewer because the specialized
<language>-reviewer agent is unavailable. Review ONLY the diff:

  git diff <base>...HEAD -- <files>

Do NOT read entire files unless the diff is ambiguous without surrounding context.
Pre-existing issues in untouched code are OUT OF SCOPE.

For each issue, output:
  - Severity: CRITICAL | HIGH | MEDIUM (skip LOW)
  - File: <path>:<line>
  - Concern: <one-sentence description>
  - Suggested direction: <what to change, NOT the patch>

Do not apply any fixes. Do not run any commands. Output the issue list only.
```

Without this template, `general-purpose` tends to read whole files, flag style nits, or attempt fixes — all of which break the pipeline's assumptions about reviewer output.

### Why this layer exists

Plugins rebrand. The same review pipeline should keep working when `everything-Codex` ships as `ecc` and again when it ships as something else. Resolving names through the harness's runtime catalog keeps the skill decoupled from any one vendor's branding decisions — the contract is *"I need an agent that reviews Go code"*, not *"I need the agent literally called `everything-Codex:go-reviewer`"*. Same reasoning as dependency injection in code: depend on capabilities, not concrete names.

Built-in skills like `code-review` are exempt — they ship with Codex itself, so their names are stable contracts and don't need this resilience layer.

## Why simplification moved into Step 1

Earlier versions ran a simplifier as the *last* step of each round, and it **applied changes directly** before verifying — bypassing the review-fixer and fix-eval gates that every correctness fix had to clear. That was an inconsistency: simplifications (which are judgment calls about clarity and ROI) got *less* scrutiny than bug fixes, not more.

Two things also changed underneath: the built-in `/simplify` was renamed to `/code-review` and **its cleanup-and-fix behavior was removed** — it now only *reports* correctness bugs at a chosen effort level. So the old Step 5 no longer had a tool that simplifies-and-edits anyway.

The fix is to treat simplification as just another **reviewer** in Step 1: it reports opportunities, those findings merge with the correctness findings, and the whole set flows through validate → evaluate → apply. Every change — bug fix or simplification — now gets the same scrutiny, and the post-fix simplification pass still happens naturally because the next loop round re-reviews the already-fixed code.

## Core loop

The pipeline runs as a loop. This is the top-level control flow — do not skip steps or exit early without meeting the stop conditions.

```
for round in 1..5:
    # Step 1 — gather independent perspectives
    findings =
        1a  Codex <lang>-reviewer agent     → correctness + domain        (Agent)
        1b  Codex reviewer                   → cross-model correctness      (Skill, --wait)
        1c  built-in code-review             → effort-tuned correctness     (Skill; effort = complexity(diff))
        1d  <prefix>:code-simplifier agent   → simplification (REPORT-only) (Agent)
    merged = merge_dedup_tag(findings)        # Step 1e
    if no correctness issue ≥ MEDIUM and no simplification candidate: STOP — clean
    validated = Step 2: review-fixer          # confirm correctness; vet simplifications
    if nothing CONFIRMED: STOP — all dismissed
    evaluated = Step 3: fix-eval              # ROI/feasibility; simplifications need a higher ROI bar
    if nothing APPROVED: STOP — nothing worth applying
    Step 4: apply approved changes + verify
    announce: "Round N complete. Starting Round N+1."
```

**Stop conditions** (any one is sufficient):
- No correctness issue at MEDIUM or above, and no simplification candidate worth applying
- All findings DISMISSED or REJECTED with clear reasoning
- No progress across 2 consecutive rounds (same findings recurring)
- 5 rounds completed

## Workflow

### Step 0: Scope, language, and complexity

Detect base branch, changed files, and primary language:

```bash
BASE=$(git rev-parse --verify main >/dev/null 2>&1 && echo "main" || echo "master")
git diff $BASE...HEAD --name-only
git diff $BASE...HEAD --stat
```

Determine the primary language from file extensions. If no code files changed, inform the user and stop.

While you have the diff stat in hand, form a quick **complexity read** of the change — you'll use it to pick the built-in code-review effort in Step 1c. You're not computing a precise score; you're answering "how much could go wrong here, and how much surface does it touch?"

### Step 1: Parallel reviewer fan-out

Gather independent perspectives. Dispatch the Agent-based reviewers (1a, 1d) concurrently in one turn, and run the Skill-based reviewers (1b, 1c) to collect their output in the same round. Cross-model and cross-method diversity is the whole point — each reviewer catches blind spots the others miss.

Resolve all plugin-namespaced names once here per *Naming resilience*, then reuse them for the rest of the loop.

#### 1a: Codex language-specific reviewer

Dispatch via Agent tool. The table below lists the **suffix** of the agent name. Combine it with the namespace prefix you resolved in *Naming resilience* — **never assume the prefix from a previous session**. Prefer a local agent of the same suffix in `~/.Codex/agents/` per the rationale there.

| Language | Agent suffix to look up |
|----------|------------------------|
| Go | `go-reviewer` |
| Python | `python-reviewer` |
| TypeScript/JS | `typescript-reviewer` |
| Rust | `rust-reviewer` |
| Java | `java-reviewer` |
| Kotlin | `kotlin-reviewer` |
| C++ | `cpp-reviewer` |
| Flutter/Dart | `flutter-reviewer` |
| Other | `code-reviewer` |

Concrete example: if the resolver finds `ecc:python-reviewer`, dispatch `Agent(subagent_type: "ecc:python-reviewer")`. If the only match is a local `python-reviewer`, dispatch `Agent(subagent_type: "python-reviewer")`.

Prompt the reviewer to focus on the **diff only** (`git diff <base>...HEAD -- <files>`), not entire files. Pre-existing issues should be noted separately but not block the review.

#### 1b: Codex reviewer

Invoke via the Skill tool using the Codex review skill name you resolved (today: `codex:review`). Pass args `"--wait --scope branch"`.

- `--wait` runs it foreground so you can collect output in the same round.
- If the Codex skill is absent from the catalog, or it runs and fails (not installed, not authenticated), log the failure and continue. Codex is additive.

#### 1c: Built-in code-review (effort-tuned)

Invoke the built-in `code-review` skill, **passing the effort level as an argument** — this is the part that's easy to get wrong. Its argument form is `[low|medium|high|xhigh|max] [--comment] [<target>]`, so invoke it like `Skill(skill: "code-review", args: "<effort> <files-if-any>")` (e.g. `args: "high"`, or `args: "high src/auth/"` to scope it). **Do not** call it bare as `Skill(skill: "code-review")` — with no argument it falls back to the session's default `/effort`, silently ignoring the complexity rubric below. Skip `--comment` here; this pipeline applies fixes locally rather than posting PR comments.

This reviewer reads the diff and reports **runtime-correctness bugs** only (inverted conditions, off-by-one, null/undefined deref, removed guards, missing `await`, swallowed errors, copy-paste variable mistakes). It **does not edit code** — it returns a short findings list (`path:line — what's wrong and the concrete failure`) or `(none)`. Because it runs inline in this orchestrator's context, its output lands directly in your context: parse each `path:line — desc` line into a Step 1e finding tagged `kind: correctness`. It doesn't emit severities, so treat each as **HIGH** going into Step 2 — review-fixer will validate and may dismiss false positives there.

It's a different *method* from the language reviewer — hunk-local and high-precision at low effort, multi-angle with cross-checking at high effort — so it's worth running alongside, not instead of, the language reviewer.

**Complexity → effort.** If the user passed an explicit effort in `$ARGUMENTS`, use that. Otherwise pick from this rubric. The levels are `low | medium | high | xhigh | max`; `xhigh` exists only on Opus 4.7 (other models fall back to `high`).

| The diff looks like… | effort |
|---|---|
| docs / config / comments / pure renames / generated code; small (<~30 lines); no logic branches | `low` |
| a localized feature or bugfix, well covered by tests, no concurrency / security / data-integrity surface | `medium` |
| new control flow or error handling, moderate cross-module change, or a fairly large diff | `high` |
| touches concurrency, security-sensitive paths, data integrity, public API contracts, auth/financial logic; or a large multi-file diff | `xhigh` |
| auth / payments / migrations, broad refactor with wide blast radius, or anywhere a missed bug is very costly | `max` |

Bias: **when unsure, round up one level.** In a review tool, missing a bug costs more than spending extra compute. Reserve `max` for genuinely critical surfaces — it's the slowest.

Emit a one-line trace so the choice is visible and overridable: `> code-review effort: high (large diff touching request-handling control flow)`.

#### 1d: Simplification reviewer (REPORT-only)

Dispatch the `code-simplifier` agent you resolved via Agent tool. This agent normally **edits code** — but in this pipeline it must only *report*, so its suggestions go through the same validate → evaluate → apply gates as everything else. Constrain it explicitly:

```
You are reviewing a diff for simplification and maintainability opportunities ONLY.
Review the diff, not entire files:

  git diff <base>...HEAD -- <files>

DO NOT edit any files. DO NOT run any commands that change code. Report only.
Behavior must be preserved — flag simplifications that are provably behavior-preserving.
Pre-existing complexity in untouched code is OUT OF SCOPE.

For each opportunity, output:
  - Kind: simplification
  - Priority: HIGH | MEDIUM | LOW   (this never blocks the loop)
  - File: <path>:<line>
  - Opportunity: <one-sentence description>
  - Suggested direction: <what to change and why it's simpler, NOT the patch>

Output the list only. If nothing qualifies, output exactly "(none)".
```

If the `code-simplifier` agent is absent from the catalog, log it and continue — this lens is additive.

#### 1e: Merge findings

Combine all reviewers into one unified list. Tag each entry so review-fixer can weigh it:

- **Source:** `lang-reviewer` | `codex` | `builtin-code-review` | `simplifier`
- **Kind:** `correctness` | `simplification`
- **Severity** (correctness): CRITICAL / HIGH / MEDIUM — or **Priority** (simplification): HIGH / MEDIUM / LOW (never blocking)
- File path and line number
- Description
- Suggested fix direction

Deduplicate: if multiple reviewers flag the same thing (same file, same line range, same concern), merge into one entry and note `source: both`/all sources — agreement increases confidence the finding is real.

### Step 2: review-fixer

Dispatch via Agent tool (`subagent_type: "general-purpose"`).

Pass the full merged finding list from Step 1 and instruct the agent to:

1. **Validate** — read the actual code and confirm the finding is real. Reviewers produce false positives, and simplification suggestions can silently change behavior. If not real (or not behavior-preserving, for simplifications), explain why and mark `DISMISSED`.
2. **Propose fix plan** — for confirmed findings, describe the minimal change needed:
   - What to change and why
   - Files and line ranges affected
   - Risk assessment (could this break something?)
3. **Do NOT apply changes** — only propose.

Output format per finding:
```
Finding: <original finding>   (kind: correctness|simplification)
Verdict: CONFIRMED | DISMISSED
Confidence: HIGH | MEDIUM | LOW
Fix Plan: <description, or N/A if dismissed>
Risk: <what could go wrong>
```

For uncertain findings, set Confidence to LOW and flag for user review.

### Step 3: fix-eval

Dispatch via Agent tool (`subagent_type: "general-purpose"`).

Pass all CONFIRMED fix plans from Step 2 and evaluate each independently:

1. **Feasibility** — can this be applied without side effects?
2. **Complexity** — how invasive is the change?
3. **ROI** — is the benefit worth the risk and effort?
4. **Review the fix plan itself** — a fix plan can introduce new problems.

For `kind: simplification` plans, apply a **higher ROI bar**: a simplification must clearly improve readability/maintainability with negligible risk, or it's not worth touching working code. Correctness fixes clear the bar more easily because the cost of leaving a real bug is high.

Verdict per fix:
- `APPROVE` — apply it
- `REJECT` — too risky, complex, or low ROI
- `ESCALATE` — cannot determine; needs user input

Output format:
```
Fix Plan: <summary>   (kind: correctness|simplification)
Verdict: APPROVE | REJECT | ESCALATE
Reason: <why>
Confidence: HIGH | MEDIUM | LOW
```

If any fix is `ESCALATE`, pause the loop and ask the user before proceeding.

### Step 4: Apply approved changes

For all APPROVED fixes, apply them directly:
- Make minimal, surgical edits
- Never suppress warnings (`//nolint`, `# noqa`, etc.) — fix the underlying code
- Never change interfaces or architectural patterns without user approval

After all changes, run language-appropriate verification:
- Go: `go build ./... && go test ./...`
- Python: `python -m pytest`
- TypeScript: `npx tsc --noEmit && npm test`
- (adapt to project's actual toolchain)

If verification fails, the failure becomes input for the next round. Then announce the round number and proceed to the next round (back to Step 1) — the re-review naturally re-checks the code you just changed, including any simplification opportunities that the fixes opened up.

### Step 5: Summary and confirmation

After the loop ends, present a summary:

```
## Auto Review Summary

**Rounds:** N/5
**Reviewers:** Codex (<language>-reviewer) + Codex + built-in code-review (effort: <level>) + simplifier
**Findings:** X (breakdown by kind, severity/priority, and source)
**Applied:** A | **Dismissed:** B | **Escalated:** C | **Remaining:** D

### Applied changes:
- `path/to/file`: <what changed and why> (kind: correctness/simplification, source: …)

### Dismissed findings:
- <finding + reason for dismissal> (source: …)

### Escalated (needs your input):
- <finding + why we can't determine the right action>

### Remaining findings:
- <finding + why it wasn't applied>
```

**DO NOT commit automatically.** Wait for the user to review and explicitly confirm.

### Step 6: Commit (only after user confirmation)

When the user confirms:
- Stage only the files modified during the review loop
- Commit with conventional commit format
- Do NOT push unless explicitly asked

## Honesty principle

Throughout this pipeline, agents may encounter situations where the correct action is unclear. The right response is to surface uncertainty to the user, not to force a conclusion:

- A reviewer flags something but the fixer isn't sure it's a real issue → `ESCALATE`
- A fix plan seems correct but could have non-obvious side effects → `ESCALATE`
- A simplification can't be proven behavior-preserving → `DISMISS` or `ESCALATE`, never apply on a hunch
- fix-eval cannot assess ROI without domain knowledge → `ESCALATE`
- **The primary `<lang>-reviewer` agent is not in the `subagent_type` catalog** → `ESCALATE` per the escalation block in *Naming resilience*. Silent fallback to `general-purpose` hides a real quality drop.
- "Unable to determine" is an acceptable and honest conclusion
