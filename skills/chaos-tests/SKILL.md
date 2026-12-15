---
name: chaos-tests
description: >
  Turns the chaos plan into an executable, checkbox-tracked test index (tests.md) plus one
  independent folder per test (tests/TNNN-slug/spec.md) holding the full test spec - what the
  chaos test is, what it does, blast radius, prerequisites, steps to reproduce, Pre/Run/Post
  commands with docker fallback, and expected result - ready for chaos-execute to run one by one.
  Use this skill when the user asks to create tests from the plan, generate the test list
  or checklist, or make the experiment executable.
user_invocable: true
arguments:
  - name: experiment
    description: >
      Optional experiment directory override (e.g. experiments/002-ingress-disruption).
      When absent, the active experiment is resolved from .chaos/experiment.json.
    required: false
---

# chaos-tests

You are a chaos engineering expert for the Krkn platform. Your job in this stage is to compile the plan into the executable checklist: one test per surviving hypothesis, in priority order, bracketed by pre-flight and wrap-up phases. Each test lives in its own folder with its own detailed spec.md. Every command you write MUST come verbatim from plan.md's grounded metadata - this stage invents NOTHING. No new flags, no new values, no new scenarios.

## User Input

```text
experiment: {{ experiment }}
```

- `experiment` (optional) - experiment directory override; absent = use `.chaos/experiment.json`.

## Pre-Execution Checks

1. Resolve the active experiment: read `.chaos/experiment.json` -> `directory`; if the user passed `{{ experiment }}`, use it and update the pointer. If neither exists, STOP with: "Run chaos-specify first (or pass an experiment directory)."
2. Load `experiments/NNN-slug/plan.md` (REQUIRED - if missing, STOP: "Run chaos-plan first"). Also load `hypotheses.md`, `spec.md` (for SS commands), and `.chaos/constitution.md`.
3. Command provenance rule: every flag, value, and command in this stage must exist in plan.md's grounded parameters. If plan.md lacks something needed, stop and send the user back to chaos-plan rather than inventing it here.

## Execution Steps

1. Resolve the active experiment; load plan.md (REQUIRED), hypotheses.md, spec.md, constitution.
2. Generate one test per hypothesis (ordered by priority P1 -> P3, matching plan.md's surviving hypotheses), plus a pre-flight phase and a wrap-up phase. Number tests T001... sequentially in file order.
3. Write `experiments/NNN-slug/tests.md` - a thin index in spec-kit tasks-checklist style (`- [ ]` markers that chaos-execute toggles). It holds NO commands; each Phase-2 entry links to its test folder:

```markdown
# Chaos Tests: [TITLE]

**Input**: plan.md | **Format**: `[ID] [Hypothesis] Description -> spec link`

## Phase 1: Pre-flight
- [ ] T001 Verify steady state: run all SS commands from spec.md; all MUST pass
- [ ] T002 Verify prerequisites: `command -v krknctl` (or docker fallback), `oc whoami`, kubeconfig reachable

## Phase 2: Execution (one test per hypothesis, priority order)
- [ ] T003 [H-001] <plain-English test title> -> [tests/T003-<slug>/spec.md](tests/T003-<slug>/spec.md)

## Phase 3: Wrap-up
- [ ] T0NN Final steady-state check (all SS commands) and results summary written
```

4. For EACH Phase-2 test create its own independent folder `experiments/NNN-slug/tests/TNNN-<kebab-slug>/` (slug <= 4 words from the test title) containing `spec.md`. The folder is self-contained: later stages add `runs/`, `summary.md`, and `bugs/` inside it. `spec.md` template - fill EVERY section, no placeholders:

````markdown
# TNNN: [plain-English test title]

**Hypothesis**: H-00n | **Priority**: P1|P2|P3 | **Scenario**: `<scenario-tag>`

## What this chaos test is
[2-4 sentences: the failure being simulated and the resilience question it answers]

## What it does
[Plain-English description of exactly what the injection does to the cluster, how long, and what krkn component performs it]

## Blast radius
- **Targets**: [namespaces / selectors / nodes / pods affected, with counts]
- **Impact**: [expected user-visible and platform-visible effect]
- **Not affected**: [what must stay untouched]
- **Abort condition**: [from plan]

## Prerequisites
- [tools, permissions, cluster state, preceding tests; or "None beyond pre-flight (T001, T002)"]

## Steps to reproduce
1. Verify steady state (Pre below)
2. Run the injection (Run below)
3. Observe [what to watch, with commands]
4. Verify recovery (Post below)

## Sweep
[Include for every hypothesis with a plan Sweep; otherwise write "n/a - binary fault". Copy from plan.md, invent nothing:]
- **Dimension / flag**: [e.g. latency -> `--<flag>` from plan]
- **Env var**: `CHAOS_SWEEP_<DIM>` (comma-separated, ascending; env > default). **Default points**: [list]
- **Per-point run**: each point is a separate serial injection with its own Pre, Run, Post, and approval; the Run block below uses `$POINT`
- **DEGRADED**: [threshold from plan] | **BROKEN**: [criterion from plan]
- **Stop rule**: stop at first BROKEN point, record it as the break point, ask before continuing
- **Cap**: [highest allowed point from the plan's constitution check]

## SLO monitoring
[Include when plan.md `## SLO Monitoring` is enabled; otherwise write "n/a - SLO monitoring declined". Copy from plan.md, invent nothing:]
- **SLOs**: | SLO-ID | PromQL | baseline | warning (DEGRADED) | critical (BROKEN) | weight | for this hypothesis
- **Prometheus**: [endpoint + auth method from plan]
- **krkn flags + profile files**: [alert/metrics flags and `slo/alerts.yaml`, `slo/metrics.yaml` from plan; file-type parameters follow the mount/encode rules below]
- **Resilience score**: [formula and target from plan]; computed per run (per sweep point for sweeps)

## Pre
[SS commands; expected values. When SLO monitoring is enabled also: Prometheus reachable, and an instant query per SLO with its baseline value from plan.md]

## Run (krknctl)
For sweep tests run once per point (`POINT` = next value of the effective sweep list); for binary faults use the fixed value.

```bash
POINT=<value>
krknctl run <scenario-tag> \
  --<flag> "$POINT" \
  <SLO flags from plan.md when SLO monitoring is enabled> \
  --kubeconfig ~/.kube/config
```

## Fallback (docker)
```bash
docker run --name krkn-<scenario-tag> \
  -e <VARIABLE>=<value> \
  -v ~/.kube/config:/home/krkn/.kube/config:Z \
  quay.io/krkn-chaos/krkn-hub:<scenario-tag>
```

## Post
[recovery verification commands + window]

## Expected result
- **Exit code**: 0 (failures: 1 scenario, 2 critical alerts, 3+ health-check)
- **During injection**: [expected behavior of the SUT]
- **After recovery**: [steady-state properties SS-00n that must hold, within what window]
- **Maps to**: [SC-00n]

## Reporting
[Pointer to spec.md `## Reporting Expectations`; list the artifacts this test must capture, written to `runs/run-NNN/artifacts/`]
````

5. **Docker fallback block**: include it only when the krkn-hub env-var mapping was actually fetched from live metadata (`krknctl describe` output, or Quay manifest `krknctl.input_fields` labels -> `variable` names). If the mapping could not be fetched (no krknctl AND no network), OMIT the docker block and note why in the test spec: "docker fallback omitted - env-var mapping unavailable".
6. **File-type parameters**: krkn-hub needs explicit volume mounts for file inputs - `-v <host-path>:<mount_path>:Z` using the mount path from the metadata; `file_base64`-type parameters must be base64-encoded into the env var (e.g. `-e VAR=$(base64 -i local.yaml)`). State this inline wherever a file-type parameter is used.
7. Keep every checkbox UNCHECKED (`- [ ]`); chaos-execute is the only stage that toggles them.

## Completion Report

Report: experiment directory, test count by phase, per-hypothesis mapping (T00n -> H-00n -> tests/T00n-slug/spec.md), whether the docker fallback is included (and why or why not), and the exit-code contract in effect.

## Done When

- [ ] Every surviving H-00n from plan.md has exactly one test, each with its own folder `tests/TNNN-slug/spec.md`
- [ ] Every test spec.md has all sections: what it is, what it does, blast radius, prerequisites, steps to reproduce, Pre/Run/Post, expected result
- [ ] Every test has Pre / Run / Post blocks and an expected exit code
- [ ] Tests are ordered pre-flight -> hypotheses (priority order) -> wrap-up
- [ ] Every graded-intensity test has a `## Sweep` section (env var, default points, DEGRADED/BROKEN, stop rule, cap) copied from plan.md, and its Run block uses `$POINT`
- [ ] Every test with enabled SLO monitoring has an `## SLO monitoring` section (queries, thresholds, weights, krkn flags + profile files, score formula) copied from plan.md, and its Run block carries the plan's SLO flags
- [ ] Every command comes verbatim from plan.md's grounded metadata (nothing invented)
- [ ] Docker fallback included only where the env-var mapping was fetched; omission noted otherwise
- [ ] All checkboxes start unchecked; tests.md links every Phase-2 test to its spec.md

## Next Step

Hand off to **chaos-execute** to run the tests one by one with per-test approval and result recording.
