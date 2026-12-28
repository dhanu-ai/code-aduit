---
name: Better Coding Audit
description: Signature-first audit for code that has just shipped. Reviews changed functions and their callers for readability, feature scalability, user-scale risks, resilience, and benchmark-backed performance. Suggests before/after function signatures with migration notes. Use after a coding session or when asked to audit recent changes.
---

# Better Coding Audit

Audit code after a successful coding session. The goal is to leave behind code that is easier to read, safer to change, and ready for the next feature or the next order of magnitude in users.

Work on **function signatures and contracts first**. Do not rewrite the implementation unless the user explicitly asks you to apply a suggestion.

## Scope

- Start from the session diff, or the functions and paths the user names.
- Audit changed or added function signatures first. Read direct callers when they reveal contract, compatibility, or migration risk.
- Expand to adjacent code only when a finding depends on it.
- Skip generated and vendored files unless they are the explicit target.
- Prefer a few high-leverage findings over exhaustive nitpicks. "No signature change needed" is a valid outcome.

## Workflow

### 1. Inventory the signatures

Build a short list of the functions touched by the session. For each, note:

- file, line, and exact signature;
- public/exported or internal;
- direct callers;
- criticality tier: **A** (money, security, safety, durability), **B** (normal production paths), **C** (glue, UI, internal helpers).

Keep the inventory focused on functions where a different shape could materially improve the code.

### 2. Capture a benchmark baseline before reviewing performance

Before making any performance claim, look for the project's existing native benchmark harness. If one applies to the changed path, run it against the current code and record the evidence described in `references/benchmark-guide.md`.

This gate is mandatory for performance findings:

- Baseline exists → cite it and use the evidence statuses in `references/benchmark-guide.md`.
- No applicable harness or baseline → mark the finding `UNMEASURED`. State what should be measured. Do not give a percentage.
- Do not install a benchmark framework or add benchmark files unless the user asks. Suggest the native harness instead.

Read `references/benchmark-guide.md` before running or interpreting a benchmark.

### 3. Audit each signature

Read `references/signature-rubric.md` for the detailed checklist and examples. Apply all four lenses, weighted by criticality tier:

| Lens | Ask |
| --- | --- |
| Contract and readability | Can a caller understand the behavior from the name, parameters, return type, errors, and invariants? |
| Feature scalability | What happens when the next option, field, mode, or caller arrives? Is the change local or does it break every call site? |
| Resilience | At this function's tier, are invalid inputs, failure modes, bounds, side effects, and dependencies explicit and predictable? |
| User-scale performance | Does the shape force copies, eager materialization, per-item I/O, N+1 calls, or unbounded work on a path that matters? |

A finding needs concrete evidence: a line of code, a call site, a test, or a benchmark. Do not report style preferences as findings.

### 4. Propose the smallest better shape

- Show a **before → after signature**. Keep implementation sketches short and only where the shape is not obvious.
- Prefer the smallest migration path: add a new shape beside the old one, adapt callers, then remove the old path. Call out breaking changes explicitly.
- If a finding changes a module boundary or shared contract, add a short design note to the finding: context, decision, alternatives considered, consequences, and what would have to be true for it to scale. Keep it to a few lines.
- Use the language's normal idiom. Do not introduce a framework, dependency, or generic abstraction unless the payoff is clear.
- Do not split one function into five prematurely, and do not add configuration for a change that may never happen.
- If a signature is already good, do not change it.

### 5. Report

Use this structure. Keep the report proportional to the size of the change.

````markdown
# Signature audit — <branch or scope>

## Scope
- `path/to/file` — functions reviewed and criticality tiers

## Benchmark baseline
- **Status:** MEASURED | UNMEASURED
- **Command:** `<command>` (if measured)
- **Context:** commit, runtime/toolchain, environment, workload
- **Result:** median / p95 / throughput and spread, or raw artifact path
- **Gap:** why no baseline exists (if unmeasured)

## Findings

### 1. <short title> — High
- **Category:** contract | extensibility | resilience | performance
- **Where:** `path/to/file.ext:line`
- **Current shape:**
  ```<language>
  <current signature>
  ```
- **Problem:** what goes wrong today or what the next change will cost.
- **Suggested shape:**
  ```<language>
  <suggested signature>
  ```
- **Why it helps:** one or two sentences tied to a lens above.
- **Migration:** smallest safe path, including callers to update.
- **Performance evidence:** MEASURED | PROJECTED | UNMEASURED | VERIFIED — details.
  Omit this line for non-performance findings.

## Next step
- One sentence naming the single change to make first, if any.
````

Prioritize **High** findings above **Medium** above **Low**:

- **High** — plausible correctness or security bug, public API break without a migration, or a scale limit the next feature/user tier will hit.
- **Medium** — real friction for the next feature, or a resilience gap on a normal production path.
- **Low** — a clear clarity improvement with no behavioral risk.

If there are no findings, say so directly and mention any residual risk that could not be assessed.

## If the user asks to apply findings

Apply only the approved findings, then:

1. Run the relevant tests.
2. Rerun the **identical** benchmark command, workload, and environment.
3. Promote the performance status to `VERIFIED` only when the result exceeds the noise band and the threshold agreed before measuring. Otherwise report "no measurable change" or the regression.
4. Never rewrite a `PROJECTED` number as if it were measured.

## Guardrails

- Never invent benchmark output, percentages, or speedups.
- No performance projection without a baseline. No `VERIFIED` without a rerun.
- Do not leave source changes behind when the user asked for an audit only.
- Do not use "nuke-proof" rules as universal law. Apply stronger resilience checks to Tier A code; do not impose C-specific rules on every language.
- Do not make a breaking API change look non-breaking. Name the affected callers and the migration.
- Keep suggestions compatible with the surrounding codebase's naming, error model, and dependency style.

## References

- `references/signature-rubric.md` — detailed signature checks, criticality tiers, and before/after examples.
- `references/benchmark-guide.md` — native benchmark discovery, per-language tools, evidence labels, projection rules.
- `references/sources.md` — research provenance for the rules in this skill.
