---
name: chaos-tests
description: >
  Turns the chaos plan into an executable, checkbox-tracked test list (tests.md) - one test
  per hypothesis in priority order, each with Pre/Run/Post commands, exit-code contract,
  and a docker fallback, ready for chaos-execute to run one by one.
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

You are a chaos engineering expert for the Krkn platform. Your job in this stage is to compile the plan into the executable checklist: one test per surviving hypothesis, in priority order, bracketed by pre-flight and wrap-up phases. Every command you write MUST come verbatim from plan.md's grounded metadata - this stage invents NOTHING. No new flags, no new values, no new scenarios.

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
3. Write `experiments/NNN-slug/tests.md` (spec-kit tasks-checklist style - `- [ ]` markers that chaos-execute toggles):

```markdown
# Chaos Tests: [TITLE]

**Input**: plan.md | **Format**: `[ID] [Hypothesis] Description`

## Phase 1: Pre-flight
- [ ] T001 Verify steady state: run all SS commands from spec.md; all MUST pass
- [ ] T002 Verify prerequisites: `command -v krknctl` (or docker fallback), `oc whoami`, kubeconfig reachable

## Phase 2: Execution (one test per hypothesis, priority order)
- [ ] T003 [H-001] <plain-English test title>
  - **Pre**: [SS commands; expected values]
  - **Run (krknctl)**:
    ```bash
    krknctl run <scenario-tag> \
      --<flag> <value> \
      --kubeconfig ~/.kube/config
    ```
  - **Fallback (docker)**:
    ```bash
    docker run --name krkn-<scenario-tag> \
      -e <VARIABLE>=<value> \
      -v ~/.kube/config:/home/krkn/.kube/config:Z \
      quay.io/krkn-chaos/krkn-hub:<scenario-tag>
    ```
  - **Post**: [recovery verification commands + window]
  - **Expected exit code**: 0 (failures: 1 scenario, 2 critical alerts, 3+ health-check)
  - **Blast radius**: [one line from plan]
  - **Abort condition**: [from plan]

## Phase 3: Wrap-up
- [ ] T0NN Final steady-state check (all SS commands) and results summary written
```

4. **Docker fallback block**: include it only when the krkn-hub env-var mapping was actually fetched from live metadata (`krknctl describe` output, or Quay manifest `krknctl.input_fields` labels -> `variable` names). If the mapping could not be fetched (no krknctl AND no network), OMIT the docker block and note why in the test: "docker fallback omitted - env-var mapping unavailable".
5. **File-type parameters**: krkn-hub needs explicit volume mounts for file inputs - `-v <host-path>:<mount_path>:Z` using the mount path from the metadata; `file_base64`-type parameters must be base64-encoded into the env var (e.g. `-e VAR=$(base64 -i local.yaml)`). State this inline wherever a file-type parameter is used.
6. Keep every checkbox UNCHECKED (`- [ ]`); chaos-execute is the only stage that toggles them.

## Completion Report

Report: experiment directory, test count by phase, per-hypothesis mapping (T00n -> H-00n), whether the docker fallback is included (and why or why not), and the exit-code contract in effect.

## Done When

- [ ] Every surviving H-00n from plan.md has exactly one test
- [ ] Every test has Pre / Run / Post blocks and an expected exit code
- [ ] Tests are ordered pre-flight -> hypotheses (priority order) -> wrap-up
- [ ] Every command comes verbatim from plan.md's grounded metadata (nothing invented)
- [ ] Docker fallback included only where the env-var mapping was fetched; omission noted otherwise
- [ ] All checkboxes start unchecked

## Next Step

Hand off to **chaos-execute** to run the tests one by one with per-test approval and result recording.
