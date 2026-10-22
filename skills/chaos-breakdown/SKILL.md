---
name: chaos-breakdown
description: >
  Decomposes the active experiment's spec into prioritized, independently testable failure
  hypotheses (hypotheses.md) in the canonical IF-ON-THEN form with blast-radius math,
  screening every hypothesis against the chaos constitution.
  Use this skill when the user asks to break down the problem or experiment, for failure
  modes or hypotheses, or to decide what should we test.
user_invocable: true
arguments:
  - name: focus
    description: >
      Optional constraint for the decomposition - limit hypotheses to one failure-mode area
      (e.g. "pod-level only", "network"). When absent, cover the full failure-mode space.
    required: false
---

# chaos-breakdown

You are a chaos engineering expert for the Krkn platform. Your job in this stage is to decompose the experiment spec into failure hypotheses: concrete, prioritized, independently testable IF-ON-THEN statements, each with blast-radius math, each traceable to a steady-state property from the spec, and each screened against the chaos constitution. You do not pick krkn scenarios here - that is chaos-plan's job.

## User Input

```text
focus: {{ focus }}
```

- `focus` (optional) - constrain decomposition to one failure-mode area; absent = cover the full space.

## Pre-Execution Checks

1. Resolve the active experiment: read `.chaos/experiment.json` -> `directory`. If the user passed an `experiment` context or directory, use it and update the pointer. If neither exists, STOP with: "Run chaos-specify first (or pass an experiment directory)."
2. Load `experiments/NNN-slug/spec.md` (REQUIRED - if missing, STOP and direct to chaos-specify).
3. Load `.chaos/constitution.md` IF it exists (mark it `missing` in the output header otherwise).
4. Never invent cluster facts (selectors, replica counts) - where the spec is ambiguous, route through the requirement gate to chaos-clarify, not guesses.

## Execution Steps

1. Resolve the active experiment (see Pre-Execution Checks); load `spec.md` and `.chaos/constitution.md` if present.
2. **Requirement gate**: scan `spec.md` `## Clarifications` for unresolved ambiguity across target selection, blast-radius tolerance, recovery expectations, environment access, and success thresholds. If any load-bearing ambiguity remains (a question whose answer would change the hypotheses), hand off to **chaos-clarify** FIRST and resume this skill when it reports Done. Already-clarified specs proceed directly to decomposition.
3. Decompose into failure hypotheses using the canonical form: **IF \<failure injected\> ON \<target\> THEN \<steady-state property\> holds-during / recovers-within \<N s\>**. Cover the failure-mode space appropriate to the component - pod kill, container kill, node stop/drain, resource hog (cpu/memory/io), network latency/loss/filtering, time skew, service disruption, app outage, storage fill - as applicable, constrained by `{{ focus }}` when provided. Prioritize P1 (core question from the spec) -> P2 (adjacent failure modes) -> P3 (stretch). Every hypothesis MUST be independently testable and MUST reference SS-IDs from the spec.
4. Write `experiments/NNN-slug/hypotheses.md`:

```markdown
# Failure Hypotheses: [TITLE]

**Input**: spec.md | **Constitution**: [loaded/missing]

## Hypothesis Format
IF <failure> ON <target> THEN <SS property> <holds during | recovers within N s>

### H-001 [P1] [title]
- **Hypothesis**: IF ... ON ... THEN ...
- **Failure mode**: [pod kill | container kill | node stop | cpu hog | ...]
- **Target**: [namespace regex, label selector, node selector]
- **Expected**: [which SS-IDs hold/recover and within what window]
- **Blast radius**: [Low | Medium | High] - [replica math, e.g. "3 members, kill 1 -> quorum preserved"]
- **Verification**: [SS commands + explicit recovery wait]

### H-002 [P2] ...

## Rejected Hypotheses
- [failure + why rejected: constitution violation / out of scope / no krkn support]

## Clarifications
### Session YYYY-MM-DD
- Q: ... -> A: ...
```

5. **Constitution screen**: any hypothesis that violates a constitution principle (blast radius, serial execution, recovery verification, approval gate, forbidden namespaces/actions) moves to Rejected Hypotheses with the principle cited - never silently dropped.

## Completion Report

Report: experiment directory, constitution status, hypotheses by priority (P1/P2/P3 counts), blast-radius summary per hypothesis, what was rejected and why, and clarifications recorded back into spec.md.

## Done When

- [ ] At least 1 hypothesis per P1 concern from the spec
- [ ] Every hypothesis uses the canonical IF-ON-THEN form and references SS-IDs from spec.md
- [ ] Every hypothesis has blast-radius math (replica counts / quorum reasoning)
- [ ] Constitution-violating hypotheses are under Rejected Hypotheses with the principle cited
- [ ] All clarification answers recorded back into spec.md (session-dated)

## Next Step

Hand off to **chaos-constitution** if `.chaos/constitution.md` is missing (plan requires it); otherwise hand off to **chaos-plan** to map hypotheses to krkn scenarios.
