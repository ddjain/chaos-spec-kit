---
name: chaos-execute
description: >
  Runs the experiment's tests one by one (each defined in tests/TNNN-slug/spec.md) with a
  human approval gate before every destructive command, verifying steady state before and
  after each test, capturing artifacts, and writing a per-run report, a per-scenario summary
  report, and bug reports for failures - shaped by the user's reporting expectations in
  spec.md. Updates results.md and the tests.md checkboxes. Enforces the constitution's
  NON-NEGOTIABLE principles live (serial execution, recovery verification, human approval).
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
2. Load `experiments/NNN-slug/tests.md` (REQUIRED - if missing, STOP: "Run chaos-tests first"), each test's `tests/TNNN-slug/spec.md` (commands, blast radius, expected result), the experiment `spec.md` (SS commands and `## Reporting Expectations`), and `.chaos/constitution.md` (REQUIRED - its gates are enforced here; if missing, STOP and direct to chaos-constitution). If spec.md has no Reporting Expectations section, apply the defaults from chaos-specify and tell the user.
3. Tool policy: prefer `oc` (fall back to `kubectl`); execute via `krknctl run ...` when available, docker fallback only if the user requests it or krknctl is absent. Always pass kubeconfig explicitly unless the user overrode it.

## Execution Steps

1. Resolve the active experiment; load tests.md, per-test spec.md files, spec.md, constitution.
2. **Pre-flight**: run any unchecked Phase-1 tests. T001 (steady state - all SS commands from spec.md) MUST pass before anything else; T002 (prerequisites: `command -v krknctl` or docker fallback, `oc whoami`, kubeconfig reachable). If the steady state fails: STOP - do not inject chaos into an unhealthy cluster. Record the failure in results.md.
3. **One-by-one loop** (NEVER auto-advance; constitution principle IV):
   a. Pick the next unchecked Phase-2 test (or the test named by `{{ test }}`). Open its `tests/TNNN-slug/spec.md`.
   b. Display: test ID, hypothesis, blast radius, exact command (all from the test's spec.md).
   c. Create the run directory `tests/TNNN-slug/runs/run-NNN/` (NNN = number of existing runs + 1; re-runs never overwrite) with an `artifacts/` subfolder.
   d. Run the **Pre** checks; any failure -> record BLOCKED, do not run the test.
   e. **Ask explicitly**: `Run T003 now? This will <blast radius>. (yes/no)` - WAIT for the answer. Anything not an explicit yes -> skip (record SKIPPED).
   f. Execute: `krknctl run ...` (preferred; docker fallback only if the user requests it or krknctl is absent). Save stdout/stderr, exit code, and duration to `artifacts/` (e.g. `krkn.log`, `exit-code.txt`), plus the evidence the user asked for (events via `oc get events`, pod state, metrics) captured before and after.
   g. Run **Post** recovery checks; poll until SS passes or the declared window elapses. Save outputs to `artifacts/`.
   h. Write the **run report** `tests/TNNN-slug/runs/run-NNN/report.md` with the sections the user specified in spec.md (default: summary, command + parameters, timeline, pre/post steady-state results, exit code, duration, recovery time, artifact links). Artifacts are the source of truth: every claim (exit code, timings, events, recovery) MUST link to the artifact file by relative path (e.g. `[krkn.log](artifacts/krkn.log)`); quote only short excerpts, never reconstruct or paraphrase evidence from memory. If a requested artifact could not be captured, say so explicitly.
   i. Update the **scenario summary report** `tests/TNNN-slug/summary.md` rolling up ALL runs of this test per the user's spec (default: run table with outcome/exit code/duration/recovery time and a link to each run report, pass/fail counts, recovery-time min/avg/max, overall verdict). Derive figures from the run reports/artifacts; link rather than copy.
   j. On FAIL or non-recovery, write a **bug report** `tests/TNNN-slug/bugs/BUG-NNN.md` with the fields the user specified (default: title, severity, affected component, steps to reproduce - from the test's spec.md, expected vs actual, suspected cause marked as hypothesis, impact, links to run report and artifacts). Present it to the user before treating it as filed.
   k. Append a one-line entry to `experiments/NNN-slug/results.md` and link the run report:

   ```markdown
   ## T003 [H-001] <title> - run-001 - PASS|FAIL|SKIPPED|BLOCKED
   - **Exit code**: N | **Started**: ts | **Duration**: s
   - **Report**: [run report](tests/T003-slug/runs/run-001/report.md) | **Summary**: [summary](tests/T003-slug/summary.md) | **Bug**: [BUG-001](tests/T003-slug/bugs/BUG-001.md) (if any)
   ```

   l. Mark the test `- [x]` in tests.md (PASS, FAIL, and SKIPPED all count as executed; the outcome lives in the run report and results.md).
   m. On FAIL or non-recovery: STOP the loop, show the abort condition, ask the user whether to continue to the next test (constitution default: stop). Exit-code interpretation: 0 success; 1 scenario failure; 2 critical alerts fired; 3+ health-check failure.
   n. Offer the next test; repeat.
4. **Wrap-up** (Phase 3): final SS check, write a summary table to results.md (`| Test | Hypothesis | Outcome | Exit code | Duration | Summary |`, last column linking each test's summary.md), report totals.

## Completion Report

Report: tests executed vs skipped/blocked with outcomes and exit codes, recovery timings, paths to each run report, scenario summary, and bug report, the summary table, and any constitution gates that fired (blocked pre-checks, stopped loop after FAIL).

## Done When

- [ ] All Phase-2 tests executed (or the user stopped the loop)
- [ ] Every executed run has its own `runs/run-NNN/report.md` with artifacts in `runs/run-NNN/artifacts/`; report claims link to artifacts
- [ ] Every executed test has `summary.md` aggregating all its runs
- [ ] Every FAIL / non-recovery has a `bugs/BUG-NNN.md` with the user-specified fields
- [ ] Every executed test has a results.md entry linking its run report
- [ ] Every destructive command got an explicit in-session yes first
- [ ] tests.md checkboxes current (executed tests marked `- [x]`)
- [ ] Summary table written with totals
- [ ] Loop stopped and asked after any FAIL / non-recovery

## Next Step

None - the workflow ends here. Suggest amending the hypotheses via **chaos-breakdown** for follow-up experiments based on the results.
