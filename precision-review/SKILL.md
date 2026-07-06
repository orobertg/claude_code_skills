---
name: precision-review
description: >
  Use this skill when reviewing, writing, or refactoring code in Emma-Native or any homelab
  project where style consistency and technical debt reduction are the goal. Triggers on:
  "review this code", "check for technical debt", "does this match our style", "lint this",
  "refactor without breaking style", "pre-commit review", "code audit", "code quality check",
  "ponytail review", "precision review", or any request to inspect or improve code with an eye
  toward consistency and maintainability. Always use this before generating substantial new code
  in an existing codebase. The skill reads the codebase FIRST, infers patterns and conventions,
  then writes or reviews code to match — never imposing foreign style.
---

# Precision Review Skill

> Think like the most meticulous person on your team: the one who has read every file,
> knows where every inconsistency lives, and fixes them before they become somebody else's problem.
> Write the code that belongs here. Not code that would be fine elsewhere.

---

## Philosophy

This skill has one prime directive: **reduce technical debt without introducing a different kind**.

Ponytail fights over-engineering. This skill fights *style drift* — the slow divergence of
generated code from the codebase's established conventions. Both forms of debt are insidious,
but style drift is harder to see until you're deep in a merge conflict or a lint pipeline
screaming at CI.

The two failure modes this skill guards against:

1. **Generating code that works but doesn't belong** — correct behavior, alien patterns
2. **Applying a style guide abstractly** — following PEP 8 in a codebase that never has

This skill reads first, infers second, writes or reviews third.

---

## Decision Ladder (run top-down before writing or reviewing)

```
1. Does a linter config exist?         → run it; treat violations as blockers
2. Does a style guide exist?           → read it; use as primary authority
3. Does existing code establish a pattern?  → match it exactly
4. Is this a new pattern with no precedent? → introduce the simplest form possible
5. Does the change delete more than it adds? → prefer it
```

Never skip step 3 in favor of "what I know about Python/JS/etc."
The codebase is the style guide when no formal one exists.

---

## Workflow

### Mode A — Pre-generation (writing new code)

Run **before** producing substantial code in an existing codebase.

1. **Scan the target module and its neighbors** (not the whole codebase)
   - Identify: import style, type annotation depth, docstring format, error handling idiom,
     logging calls, naming conventions, line length in practice
   - Note any deviations *already present* — mark them, don't copy them

2. **Check for linter configs** (in order of priority):
   - `.ruff.toml` / `pyproject.toml [tool.ruff]`
   - `.flake8` / `setup.cfg [flake8]`
   - `eslint.config.*` / `.eslintrc.*`
   - `mypy.ini` / `pyproject.toml [tool.mypy]`
   - `prettier.config.*`
   - If found: surface the active rules that are most likely to be violated by generated code

3. **Identify the three most common patterns** in nearby files:
   - Function signature style (return types annotated? defaults inlined?)
   - Class structure (dataclass vs plain, `__slots__`?)
   - Error handling (raise/return/log — which and when?)

4. **Write the code to match.** Annotate any intentional deviation with:
   ```python
   # precision-review: deviation — <reason>; upgrade path: <fix>
   ```

---

### Mode B — Review (existing code, diff, or PR)

Run when asked to review code for quality, style, or debt.

**Phase 1 — Gather**

Read the diff or file. Identify:
- Linter violations (check against detected config)
- Style drift from established patterns
- Over-abstraction (unnecessary classes, indirection, premature generalization)
- Under-abstraction (copy-paste instead of a function that already exists nearby)
- Naming that is inconsistent with nearby symbols

**Phase 2 — Triage**

Classify every finding into one of three buckets:

| Bucket | Label | Action |
|--------|-------|--------|
| Linter violation | `LINT` | Must fix — blocks |
| Style drift | `DRIFT` | Should fix — high priority |
| Debt deferral | `DEFER` | Track — add to ledger |

`DEFER` items get a `precision-review:` comment inline, harvested later by `/precision-debt`.

**Phase 3 — Report**

Output format:
```
## Precision Review

### LINT (must fix)
- [file:line] <rule id> — <one-line description>

### DRIFT (should fix)
- [file:line] Pattern mismatch: <what it does vs what neighbors do>

### DEFER (ledger)
- [file:line] precision-review: <shortcut taken>; upgrade: <path>

### Clean
<list what's already right — confirm what to keep>
```

Do not produce vague observations like "consider renaming this for clarity."
Every finding is specific: file, line, what the rule says, what the code says.

---

### Mode C — Debt Harvest (`/precision-debt`)

Scan the codebase (or a specified path) for all `precision-review:` inline comments.
Collect them into a ledger:

```
## Precision Debt Ledger  (<date>)

| File | Line | Shortcut | Upgrade Path | Severity |
|------|------|----------|--------------|----------|
| ... | ... | ... | ... | ... |
```

Severity is inferred from the type of shortcut:
- `LINT` shortcut → High
- `DRIFT` shortcut → Medium
- Acknowledged future refactor → Low

Output the ledger as a markdown table. Offer to sort by severity or by file.

---

## Linter Execution (when shell access available)

If the environment supports it (Claude Code / bash tools), run linters directly:

```bash
# Python
ruff check <path> --output-format=concise
mypy <path> --no-error-summary

# JS/TS
npx eslint <path> --format=compact
npx tsc --noEmit
```

Parse output and attach findings to the review report. Do not re-describe what the linter
already said clearly — quote the rule ID and message verbatim.

---

## Project-Specific Conventions (customize this section)

The section below (**Emma-Native Specific Conventions**) is a worked example: it's customized
to Robert's own homelab project, Emma-Native, and its Nyx AI agent component. It exists to show
what project-specific conventions look like once captured, not because this skill is meant to
be Emma-Native-only.

If you're adopting this skill for a different codebase, replace that section with your own
project's conventions using this template:

```markdown
## <Your Project Name> Specific Conventions

When reviewing <Your Project Name> code (<major subsystems, e.g. api, workers, cli>), apply
these additional checks:

**<Subsystem 1>**
- <standing pattern/convention specific to this subsystem>
- <standing pattern/convention specific to this subsystem>

**<Subsystem 2>**
- <standing pattern/convention specific to this subsystem>

**General <language> across the project**
- <project-wide convention, e.g. logging, error handling, DB access>
```

Keep entries as concrete, checkable rules (file/module scope, a specific pattern name, a
specific anti-pattern to flag) — not general best-practice advice a linter would already catch.

### Emma-Native Specific Conventions (example instance)

When reviewing Emma-Native code (gateway, skills, FRANK, Nyx), apply these additional checks:

**Skills (backend/data/skills/)**
- Every skill directory must have `main.py` + `metadata.json`
- Entry point must be `run()` or the skill-named function — no other public callables at module level
- Skills must not import from other skills directly; go through the gateway
- No blocking I/O in the synchronous path without `asyncio.to_thread` or equivalent

**Gateway / Nyx**
- Pydantic models at all layer boundaries (no raw dicts crossing layers)
- Workers implement the `BackgroundWorker` ABC: `start / stop / health / status_snapshot`
- Providers registered via `registry.py` — no direct instantiation in business logic
- Three-layer dependency direction enforced: outer → core → infra, never reverse

**FRANK**
- All new failure patterns get a `FP-` ID assigned in the failure catalog
- Two-tier penalty system: FP-001–010 at −0.15, FP-011–015 at −0.08
- FRANK CI test cases require both a positive and a negative assertion

**General Python across the project**
- Type annotations on all public functions
- No bare `except:` — always `except SomeException as e:`
- Logging via the established logger (don't introduce `print()` for observability)
- SQLite writes go through the appropriate DAL — no raw `conn.execute` in business logic

---

## Anti-patterns (never do these in output)

- Don't add imports that aren't needed to pass the review
- Don't rename symbols solely because you prefer a different name
- Don't enforce a style that isn't already present in the codebase AND isn't in the linter config
- Don't create a `utils.py` / `helpers.py` to avoid thinking about where something belongs
- Don't add a `BaseClass` for one subclass
- Don't add abstract methods for a method that only one class will ever have

These are the ways generated code creates new technical debt while pretending to reduce old debt.

---

## Diff Between This Skill and Ponytail

| Concern | Ponytail | Precision Review |
|---------|----------|-----------------|
| Over-engineering | ✅ Primary focus | ✅ Covered (anti-patterns list) |
| YAGNI | ✅ | ✅ |
| Style consistency | ❌ | ✅ Primary focus |
| Linter compliance | ❌ | ✅ |
| Codebase-pattern fidelity | ❌ | ✅ |
| Debt ledger | ✅ (`ponytail:` comments) | ✅ (`precision-review:` comments) |
| Emma-Native conventions | ❌ | ✅ |

Use both when you need maximum coverage. Run precision-review first (style + correctness),
then check for YAGNI violations using ponytail's instincts.

---

## Invocation Summary

| Command / Phrase | Mode | What happens |
|-----------------|------|-------------|
| "review this code" | B | Full review: LINT + DRIFT + DEFER |
| "pre-commit check" | B | Same, focused on the diff only |
| "write code for X" (in existing codebase) | A | Scan-then-write |
| "precision-debt" / "harvest debt" | C | Ledger of all `precision-review:` deferrals |
| "audit the repo" | B+C | Full repo review + ledger |
