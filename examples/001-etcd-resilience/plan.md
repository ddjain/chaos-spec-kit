# Chaos Test Plan: etcd Member Loss Resilience

## Constitution Check

**GATE result: PASS.** No hypothesis violates a constitution principle:

| Hypothesis | I. Blast Radius | II. Serial Execution | III. Recovery Verification | IV. Approval Gate | V. Observability |
|---|---|---|---|---|---|
| H-001 | PASS — kill 1 of 3 (N-1 limit: 2; 1 ≤ 2), quorum 2 preserved | PASS — single test | PASS — SS polled to 120 s | PASS — gate at execute time | PASS — events/state captured |
| H-002 | PASS — 1 container of 1 member | PASS — single test | PASS — SS polled to 60 s | PASS — gate at execute time | PASS |
| H-003 | MOVED TO REJECTED — no krkn support for container-clock skew (pod branch display-only, node branch requires NTP off) — see hypotheses.md Rejected Hypotheses |

Constitution-violating hypotheses (kill 2 members) were already screened into Rejected Hypotheses by chaos-breakdown; the clock-skew hypothesis was rejected at plan time for lack of a real krkn injection (upstream source verified).

## Technical Context
- krknctl: absent on the planning runner → Quay fallback (krkn-hub v5.2.12 manifest metadata, fetched 2026-10-22)
- Cluster access: none from the planning runner — catalog values marked `unverified — confirm on cluster`. Catalog row: etcd / `openshift-etcd` / `k8s-app=etcd` (verified against krkn upstream `scenarios/openshift/`)
- Execution engine: krknctl (primary), krkn-hub docker (fallback)

## Scenario Mapping

| Hypothesis | Scenario tag | Why | Metadata source |
|---|---|---|---|
| H-001 | `pod-scenarios` | Pod kill of 1 etcd member — krkn's pod-kill scenario supports label-scoped, count-limited kills | Quay manifest `krknctl.input_fields` (v5.2.12) |
| H-002 | `container-scenarios` | Container-level kill of `etcd` container in one member pod | Quay manifest `krknctl.input_fields` (v5.2.12) |
| ~~H-003~~ | ~~`time-scenarios`~~ | Rejected before mapping — no real clock-skew injection exists (see Constitution Check note); retained below as a tooling-limitation reference only | upstream plugin source |

## Test Design

### H-001 → pod-scenarios
- **Target resolution**: catalog row (etcd → `openshift-etcd`, `k8s-app=etcd`) — `unverified — confirm on cluster` at execute time via `oc get pods -n openshift-etcd --show-labels`
- **Parameters** (from Quay manifest `krknctl.input_fields`, krkn-hub v5.2.12):

  | flag | value | source |
  |---|---|---|
  | `--namespace` | `openshift-etcd` | catalog |
  | `--pod-label` | `k8s-app=etcd` | catalog |
  | `--disruption-count` | `1` | user (constitution principle I; manifest default is also `1`) |
  | `--kill-timeout` | `180` | krknctl default |
  | `--expected-recovery-time` | `120` | user (spec SC-001 2-minute window; manifest default is also `120`) |
  | `--execution` | `serial` | krknctl default (allowed: `serial`, `parallel`) |

  Docker env-var mapping: `NAMESPACE=openshift-etcd`, `POD_LABEL=k8s-app=etcd`, `DISRUPTION_COUNT=1`, `KILL_TIMEOUT=180`, `EXPECTED_RECOVERY_TIME=120`, `EXECUTION=serial`.
- **Blast radius check**: 3 members, kill 1 → 2 survive ≥ quorum 2. Constitution principle I limit is N-1 = 2; we kill 1. PASS.
- **Recovery verification**: SS-001 (label-scoped count `oc get pods -n openshift-etcd -l k8s-app=etcd --no-headers | wc -l` → 3, and `oc wait --for=condition=Ready pod -l k8s-app=etcd -n openshift-etcd --timeout=10s` → exit 0), SS-002 (`oc get co etcd` → Available=True), SS-003 (no unavailable operators); poll every 15 s up to 120 s
- **Abort condition**: SS-002 reports Degraded=True for more than 60 s during injection, or quorum loss observed (API server errors on `oc` calls); stop and investigate

### H-002 → container-scenarios
- **Target resolution**: catalog row (etcd → `openshift-etcd`, `k8s-app=etcd`, container `etcd`) — `unverified — confirm on cluster` at execute time
- **Parameters** (from Quay manifest `krknctl.input_fields`, krkn-hub v5.2.12):

  | flag | value | source |
  |---|---|---|
  | `--namespace` | `openshift-etcd` | manifest default |
  | `--label-selector` | `k8s-app=etcd` | manifest default |
  | `--container-name` | `etcd` | manifest default |
  | `--disruption-count` | `1` | user (constitution principle I; manifest default is also `1`) |
  | `--expected-recovery-time` | `60` | user (H-002 window) |

  Docker env-var mapping: `NAMESPACE=openshift-etcd`, `LABEL_SELECTOR=k8s-app=etcd`, `CONTAINER_NAME=etcd`, `DISRUPTION_COUNT=1`, `EXPECTED_RECOVERY_TIME=60`.
- **Blast radius check**: 1 container in 1 of 3 members; 2 members serving throughout, quorum preserved. Constitution principle I: kill count 1 ≤ N-1 = 2. PASS.
- **Recovery verification**: SS-001/SS-002/SS-003; poll every 15 s up to 60 s
- **Abort condition**: pod not Running after container kill, or SS-002 Degraded=True persisting > 60 s

### H-003 → rejected at plan time (no test designed)
Rejected during grounding, not planned: no krkn scenario can inject a container-clock fault. Verified against upstream `krkn/scenario_plugins/time_actions/time_actions_scenario_plugin.py`:
- **Pod branch** (`--object-type pod`): execs `date --date 00-01-01` — display-only, no `--set` — so the container clock is never changed. Any "test" of clock skew via this path would vacuously pass (contrary to constitution principle III's intent). Also note: with `--namespace` + `--label-selector` the branch loops over ALL matching pods (would sweep all 3 members); there is no disruption-count knob.
- **Node branch** (`--object-type node`): requires NTP disabled on the node (`timedatectl` check; standard OpenShift runs chronyd, so the scenario logs "skew will have no effect, skipping") and targets the node itself — out of scope per spec.md.
- No rollback exists either way (`krknctl.has_rollback=false`).

Decision recorded in hypotheses.md Rejected Hypotheses; revisit if krkn ships a real container-clock fault injection.
