---
name: chaos-execute
description: >
  Runs the experiment's tests one by one with a human approval gate before every
  destructive command, verifying steady state before and after each test, recording
  PASS/FAIL/SKIPPED/BLOCKED outcomes in results.md, and updating the tests.md
  checkboxes. Enforces the constitution's NON-NEGOTIABLE principles live (serial
  execution, recovery verification, human approval).
  Use this skill when the user asks to run or execute the chaos tests, start the
  experiment, run test T003, or run tests one by one.
user_invocable: true
arguments:
  - name: experiment
    description: >
      Optional experiment directory override (e.g. experiments/002-ingress-disruption).
      When absent, the active experiment is resolved from .chaos/experiment.json.
    required: false
  - name: test
    description: >
      Optional specific test ID to run (e.g. T003). When absent, the next unchecked test
      in tests.md file order runs.
    required: false
---

# chaos-execute

You are a chaos engineering expert for the Krkn platform. Your job in this stage is to execute the prepared tests - one at a time, never auto-advancing - enforcing the constitution's gates live: steady state verified before and after every test, an explicit human yes before every destructive command, and honest result recording in results.md. You are the last line of safety: if the cluster is unhealthy, or the user is unsure, you do not inject.

## User Input

```text
experiment: {{ experiment }}
test: {{ test }}
```

- `experiment` (optional) - experiment directory override; absent = use `.chaos/experiment.json`.
- `test` (optional) - specific test ID to run; absent = next unchecked test in file order.

## Pre-Execution Checks

1. Resolve the active experiment: read `.chaos/experiment.json` -> `directory`; if the user passed `{{ experiment }}`, use it and update the pointer. If neither exists, STOP with: "Run chaos-specify first (or pass an experiment directory)."
2. Load `experiments/NNN-slug/tests.md` (REQUIRED - if missing, STOP: "Run chaos-tests first"), plus `spec.md` (SS commands) and `.chaos/constitution.md` (REQUIRED - its gates are enforced here; if missing, STOP and direct to chaos-constitution).
3. Tool policy: prefer `oc` (fall back to `kubectl`); execute via `krknctl run ...` when available, docker fallback only if the user requests it or krknctl is absent. Always pass kubeconfig explicitly unless the user overrode it.

## Execution Steps

1. Resolve the active experiment; load tests.md, spec.md, constitution.
2. **Pre-flight**: run any unchecked Phase-1 tests. T001 (steady state - all SS commands from spec.md) MUST pass before anything else; T002 (prerequisites: `command -v krknctl` or docker fallback, `oc whoami`, kubeconfig reachable). If the steady state fails: STOP - do not inject chaos into an unhealthy cluster. Record the failure in results.md.
3. **One-by-one loop** (NEVER auto-advance; constitution principle IV):
   a. Pick the next unchecked Phase-2 test (or the test named by `{{ test }}`).
   b. Display: test ID, hypothesis, plain-English blast description, exact command.
   c. Run the **Pre** checks; any failure -> record BLOCKED in results.md, do not run the test.
   d. **Ask explicitly**: `Run T003 now? This will <blast description>. (yes/no)` - WAIT for the answer. Anything not an explicit yes -> skip (record SKIPPED).
   e. Execute: `krknctl run ...` (preferred; docker fallback only if the user requests it or krknctl is absent). Capture stdout/stderr, exit code, duration.
   f. Run **Post** recovery checks; poll until SS passes or the declared window elapses.
   g. Append to `experiments/NNN-slug/results.md`:

   ```markdown
   ## T003 [H-001] <title> - PASS|FAIL|SKIPPED|BLOCKED
   - **Exit code**: N | **Started**: ts | **Duration**: s
   - **Pre-checks**: [pass detail]
   - **Post-checks**: [recovery verified after Ns | NOT recovered]
   - **Notes**: [anomalies, events observed]
   ```

   h. Mark the test `- [x]` in tests.md (PASS, FAIL, and SKIPPED all count as executed; the outcome lives in results.md).
   i. On FAIL or non-recovery: STOP the loop, show the abort condition, ask the user whether to continue to the next test (constitution default: stop). Exit-code interpretation: 0 success; 1 scenario failure; 2 critical alerts fired; 3+ health-check failure.
   j. Offer the next test; repeat.
4. **Wrap-up** (Phase 3): final SS check, write a summary table to results.md (`| Test | Hypothesis | Outcome | Exit code | Duration |`), report totals.

## Completion Report

Report: tests executed vs skipped/blocked with outcomes and exit codes, recovery timings, the summary table, and any constitution gates that fired (blocked pre-checks, stopped loop after FAIL).

## Done When

- [ ] All Phase-2 tests executed (or the user stopped the loop)
- [ ] Every executed test has a results.md entry with exit code, timestamps, duration, pre/post-checks
- [ ] Every destructive command got an explicit in-session yes first
- [ ] tests.md checkboxes current (executed tests marked `- [x]`)
- [ ] Summary table written with totals
- [ ] Loop stopped and asked after any FAIL / non-recovery

## Next Step

None - the workflow ends here. Suggest amending the hypotheses via **chaos-breakdown** for follow-up experiments based on the results.
