---
name: ponytail
description: >
  Use this skill before implementing any requested code change, and during any code review,
  to guard against over-engineering, dead code, unconsolidated duplication, and architecture
  drift caused by literal compliance with quick-fix requests. Triggers on: "add this feature",
  "quick fix", "just make it work", "patch this", "add a flag for", "handle this edge case",
  "refactor this", "clean this up", "does this add unnecessary complexity", "am I over-engineering
  this", "check for dead code", "ponytail", "ponytail review", or any request to write new code,
  extend existing code, or fix a bug in an existing codebase. This is the companion skill to
  precision-review: precision-review enforces STYLE fidelity (matching existing patterns),
  ponytail enforces SCOPE fidelity (matching existing architecture and not adding what isn't
  needed). Always run ponytail before writing code in response to a bug report or feature
  request — not just when asked to review.
---

# Ponytail Skill

> The best code is the code that was never written. The second best is the code that
> already exists and just needed to be called, not copied.

---

## Philosophy

Precision-review asks: *"does this match how the codebase already does things?"*
Ponytail asks: *"should this exist at all, in this form, in this place?"*

Both fight technical debt. They fight it from opposite directions:

| | precision-review | ponytail |
|---|---|---|
| Failure mode guarded against | Code that works but looks foreign | Code that works but shouldn't be there, or contradicts the architecture it's landing in |
| Direction of drift | Style drift | Scope drift / architecture drift |
| Typical trigger | "write this" | "fix this" / "add this" |

Ponytail has one prime directive: **the literal request is not the whole request.**
When Robert asks for a quick fix, he is asking for the problem to go away — he is not
asking to override the architecture he already built, unless he says so explicitly.
Treating "make X work" as license to bypass the DAL, add a new abstraction, or hand-roll
something a validator/registry/gateway already does is a silent architecture violation,
even though it satisfies the literal words of the request.

---

## The Four Failure Modes

### 1. Over-engineering
Adding abstraction, configurability, or generality the current requirement doesn't call for.
A `BaseClass` for one subclass. A plugin system for one plugin. A config flag for a case
that hasn't happened yet.

### 2. Dead code
Code that is written, merged, and then never called again — either because the request
changed mid-implementation, or because a "just in case" branch/helper/param was added and
never wired up.

### 3. Non-consolidation
Writing new logic that duplicates something that already exists nearby (a helper, a DAL
method, a validator) instead of finding and reusing it. This is over-engineering's quieter
sibling: not too much abstraction, but a missed opportunity to use the abstraction that's
already there.

### 4. Architecture-contradiction quick fixes (the one nothing else catches)
Implementing a literal request in a way that technically works but bypasses or contradicts
a standing pattern — because the user's request didn't specify "and please respect the
existing architecture," and an AI coding agent defaults to the shortest path to "done."
Example: user says "just add a `print` here so I can see the value" in a codebase where
Emma-Native's convention is logger-only, no bare `print()`. Complying literally adds debt;
complying silently-differently (swapping to logger without saying anything) hides a decision
the user should get to weigh in on.

**The fix for #4 is not "do what I think is right instead."** It's: surface the conflict,
state the standing pattern, propose the fix that follows it, and let the user override if
they actually want the literal thing. Silent substitution is still a violation — of the
user's autonomy this time, not the architecture.

---

## Decision Ladder (run before writing any requested change)

```
1. Does the request, taken literally, contradict an existing pattern/architecture layer?
   → STOP. Surface the conflict explicitly before writing code. Do not silently comply
     or silently "fix" the request in either direction.
2. Does solving this require new code, or does equivalent code already exist nearby?
   → Search first (grep/glob for similar function names, similar DAL calls, similar
     validators). If found, reuse or extend it. Do not write a parallel implementation.
3. Does the fix require a new abstraction (class, interface, config layer)?
   → Only if there are ALREADY 2+ concrete cases needing it. One case = inline it.
4. Will any code path introduced by this change become unreachable once the fix lands?
   → Remove it in the same change. Don't leave the old path "just in case."
5. Is the simplest correct fix smaller than what's being proposed?
   → Prefer it. Simpler is the default, not the fallback.
```

Step 1 runs even when the user seems certain. Certainty about *what* to build is not the
same as certainty about *whether it fits where it's going.*

---

## Workflow

### Mode A — Pre-implementation gate (run before writing code for a bug fix or feature request)

1. **Restate the request as a literal instruction** and check it against known architecture
   constraints for the target area (e.g., Emma-Native's three-layer dependency direction,
   skills-must-not-import-skills, SQLite-writes-through-DAL-only, Pydantic-at-boundaries).
2. **If there's a conflict**, stop and report it in this form before writing anything:
   ```
   ⚠️ Ponytail: architecture conflict
   Requested: <literal ask>
   Standing pattern: <what the codebase already does, with file:line if available>
   Options:
     (a) Follow the requested literal fix anyway (breaks the pattern)
     (b) Follow the standing pattern instead (small rewrite of the ask)
   Recommendation: <a or b, with one line of reasoning>
   ```
   Wait for the user's choice before writing code, unless they've already indicated which
   they want.
3. **If no conflict**, search for existing implementations of the same need before writing
   new code:
   ```bash
   grep -rn "<likely function/pattern name>" <target dir and neighbors>
   ```
   If something equivalent exists, extend or call it. Note in the response what was reused.
4. **Write the smallest correct version.** No speculative parameters, no config knobs for
   a single caller, no new base class for a single implementation.

### Mode B — Review (existing code, diff, or PR)

**Phase 1 — Gather**
- Over-engineering: abstractions with only one concrete user; config surfaces nobody sets;
  interfaces with one implementation
- Dead code: functions/branches/imports with no live call site (see tooling below)
- Non-consolidation: near-duplicate logic that could call a shared helper instead
- Architecture-contradiction: code that satisfies its ticket but bypasses a layer, registry,
  or DAL that exists specifically to be the single path for that kind of operation

**Phase 2 — Triage**

| Bucket | Label | Action |
|---|---|---|
| Dead code | `DEAD` | Remove — blocks |
| Over-engineering | `OVER` | Simplify — high priority |
| Non-consolidation | `DUPE` | Consolidate — high priority |
| Architecture contradiction | `ARCH` | Flag for user decision — blocks until resolved |

**Phase 3 — Report**
```
## Ponytail Review

### ARCH (needs a decision)
- [file:line] Bypasses <layer/pattern>; standing approach is <X>

### DEAD (remove)
- [file:line] <symbol> has no call site as of this diff

### OVER (simplify)
- [file:line] <abstraction> has 1 concrete user; inline it

### DUPE (consolidate)
- [file:line] duplicates <existing symbol at file:line>; call it instead

### Clean
<confirm what's already appropriately scoped — don't only report problems>
```

---

## Dead Code Detection Tooling

Run these when shell access is available, before declaring code dead from inspection alone —
static analysis catches call sites inspection misses (dynamic dispatch, string-based routing).

```bash
# Python
pip install vulture --break-system-packages --quiet
vulture <path> --min-confidence 80

# JS/TS — unused exports, files, and dependencies
npx knip

# TS specifically — unused exports
npx ts-prune

# Unused dependencies (any Node project)
npx depcheck
```

Cross-check tool output against dynamic call patterns before removing anything ponytail
flags in codebases with reflection-style dispatch (e.g., Emma's skill trigger system, which
loads `main.py`/`run()` by convention rather than direct import) — a skill entry point can
look "unused" to static analysis and still be load-bearing.

---

## Emma-Native / Homelab-Specific Architecture Constraints

Ponytail's `ARCH` bucket checks a requested change against these standing patterns before
implementing, same list precision-review already tracks — the difference is ponytail applies
it to *requests*, precision-review applies it to *written code*:

- Skills (`backend/data/skills/`): no direct imports between skills; entry point is `run()`
  or the skill-named function only; no blocking I/O without `asyncio.to_thread`
- Gateway/Nyx: three-layer dependency direction (outer → core → infra, never reverse);
  Pydantic models at every layer boundary, never raw dicts; providers go through `registry.py`
- FRANK: new failure patterns get an `FP-` ID in the catalog, not an inline ad-hoc check
- SQLite: writes go through the DAL, never raw `conn.execute` in business logic — this is
  the single most common place a "quick fix" silently bypasses architecture
- General: no `print()` for observability (logger only); no bare `except:`

If a requested quick fix touches any of these and the literal ask would violate the
constraint, that's an automatic `ARCH` flag — surface it, don't silently pick a side.

---

## Anti-patterns (what ponytail itself must never do)

- Never silently rewrite a user's literal request to match architecture without saying so
- Never add complexity to *prevent* future over-engineering (no meta-abstraction)
- Never block a fix over an `ARCH` conflict without proposing the alternative in the same message
- Never flag something as dead code without running the static-analysis tool where available
- Never treat "this is how a well-architected system would do it" as license to skip asking
  when the user's literal request and the standing pattern diverge — the user decides, ponytail surfaces

---

## Using Ponytail With Precision-Review

Run in this order when both apply:
1. **Ponytail Mode A** first — catch architecture conflicts and duplication before code exists
2. **precision-review Mode A** — write the agreed-upon fix in the codebase's actual style
3. **Ponytail Mode B** — check the result for dead code / leftover speculative surface
4. **precision-review Mode B** — check the result for style drift

For review-only requests ("review this PR"), run both Mode B passes and merge the reports
under one heading, since the buckets don't overlap (`LINT`/`DRIFT`/`DEFER` vs `ARCH`/`DEAD`/`OVER`/`DUPE`).

---

## Invocation Summary

| Command / Phrase | Mode | What happens |
|---|---|---|
| "add X" / "fix Y" / "quick fix for Z" (in existing codebase) | A | Architecture gate → consolidation search → minimal implementation |
| "review this" / "check for over-engineering" | B | Full review: ARCH + DEAD + OVER + DUPE |
| "am I over-engineering this" | B (OVER focus) | Just the OVER bucket, applied to what's described |
| "check for dead code" | B (DEAD focus) | Run static tools, report unreferenced symbols |
| "ponytail" / "ponytail review" | A or B | Infer from context: request → A, existing code → B |
