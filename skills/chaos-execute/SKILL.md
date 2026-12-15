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
   **Sweep tests** (spec.md has a `## Sweep` section): the steps a-n above apply per sweep POINT, not per test. Each point is its own serial injection and its own run (`runs/run-NNN/`, point value in the report title and artifact names).
   - **Resolve the effective points**: read the env var named in the test's Sweep section (`CHAOS_SWEEP_<DIM>`, comma-separated); if unset use the default points. Reject unsorted lists, values outside the flag's type/`allowed_values`, and any value above the Cap or `CHAOS_SWEEP_MAX_<DIM>` (tell the user which values were dropped and why). Show the effective list and its source (env | plan default) before the first injection.
   - **Per point**: Pre check -> explicit yes for THAT point (`Run T005 at latency=500 ms now? ...`) -> inject with `POINT=<value>` -> collect evidence during injection (latency/error-rate/restart counts/alerts, whatever the plan names) -> Post recovery check -> classify the point **PASS** (SS held, no metric crossed warning), **DEGRADED** (SS held, a warning threshold crossed), or **BROKEN** (SS violated or no recovery in window). Recovery MUST be verified before the next point; if the cluster does not return to steady state, STOP the sweep.
   - **Stop rule**: stop ascending at the first BROKEN point, record it as the break point, and ask the user whether to (a) refine between the last non-broken point and the break point (one extra injection at the midpoint, each with its own yes), (b) continue to higher points, or (c) end the sweep. Default is to end.
   - **Report**: `summary.md` MUST include a sweep table `| Point | Outcome | Exit code | Key metric | Recovery time | Run report |`, plus the **last good point**, **first degraded point**, and **break point** (or "no break up to <max>"). Behaviour changes between points (retries, leader election, alert firing, error-rate jump) are called out with links to the artifacts.
   - **Bugs**: every bug found at a point gets `bugs/BUG-NNN.md` that states the sweep point where it first appeared, the preceding point that was clean, and repro steps with that exact `POINT` and env var. A bug that appears at a point below the SLO anchor is higher severity than one only beyond it.
   - **results.md**: one entry per point (`## T005 [H-003] <title> @ latency=500ms - run-003 - PASS|DEGRADED|FAIL|SKIPPED|BLOCKED`); the test checkbox in tests.md is marked `- [x]` when the sweep ends (completed, stopped at break point, or stopped by the user).

   **SLO monitoring and resilience score** (test spec.md has an `## SLO monitoring` section with SLOs; per run, and per point for sweeps):
   - **Before injection**: instant-query every SLO against Prometheus (endpoint/auth from the spec; `oc whoami -t`) and save to `artifacts/slo-baseline.json`. A critical SLO already breached = unhealthy cluster -> BLOCKED, do not inject. Prometheus unreachable -> say so, mark the run's SLO results `unverified`, and ask whether to proceed without SLO monitoring; never fabricate values.
   - **During/after**: the SLO flags from the test spec make krkn evaluate the alert profile and capture metrics - save krkn's alert/metrics output to `artifacts/`. Independently, query each SLO with `query_range` over `[injection start, recovery end]` through the Prometheus API and save `artifacts/slo-eval.json`; this is the source of truth. Note any disagreement between krkn alerts and the direct evaluation.
   - **Classify per SLO**: MET (never past warning), WARNING (warning crossed, critical not), BREACHED (critical crossed). Record worst value and time-to-recover for each. Run outcome: any BREACHED -> FAIL/BROKEN (consistent with exit code 2 on critical alerts); any WARNING -> DEGRADED; else PASS.
   - **Resilience score** with the plan's formula (`100 * sum(weight * met) / sum(weight)`; met 1 / warning 0.5 / breached 0) and compare with the plan's target. Put an SLO table (SLO, baseline, worst, threshold, verdict, link to `slo-eval.json`) and the score in the run report; if SLOs are unverified, the score is `N/A`, not a number.
   - **Summary and results**: `summary.md` shows score per run/point (trend across the sweep), the lowest score, and the highest point where all critical SLOs stayed MET (the SLO-compliant range). Add `Score: NN/100` to each results.md entry. Bug reports name the breached SLO, its threshold, and the point where it first breached.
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
- [ ] Every sweep test: effective points resolved from env (or plan default), validated, shown to the user; each point run serially with its own approval and recovery check; stopped at first BROKEN point; summary.md has the sweep table with last good / first degraded / break point
- [ ] Every test with SLO monitoring: SLO baseline captured, direct Prometheus evaluation saved, per-run/per-point resilience score in report, summary and results.md (or `N/A` with reason when Prometheus was unreachable)
- [ ] Summary table written with totals
- [ ] Loop stopped and asked after any FAIL / non-recovery

## Next Step

None - the workflow ends here. Suggest amending the hypotheses via **chaos-breakdown** for follow-up experiments based on the results.
