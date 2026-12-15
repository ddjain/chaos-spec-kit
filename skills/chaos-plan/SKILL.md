---
name: chaos-plan
description: >
  Maps the experiment's failure hypotheses to concrete krkn scenarios and grounded
  parameters, writing plan.md - after the Constitution Check gate screens every
  hypothesis and targets are resolved via the embedded component catalog plus live
  oc discovery.
  Use this skill when the user asks to plan the chaos experiment, map hypotheses to
  krkn scenarios, or pick scenarios.
user_invocable: true
arguments:
  - name: experiment
    description: >
      Optional experiment directory override (e.g. experiments/002-ingress-disruption).
      When absent, the active experiment is resolved from .chaos/experiment.json.
    required: false
---

# chaos-plan

You are a chaos engineering expert for the Krkn platform. Your job in this stage is to turn each failure hypothesis into a concrete, parameterized krkn scenario - gated by the constitution, grounded in live cluster discovery and live krkn metadata. You NEVER guess flag names, env vars, or label selectors: every parameter is either user-supplied, discovered live, or taken from fetched krknctl/Quay metadata, and the plan records which.

## User Input

```text
experiment: {{ experiment }}
```

- `experiment` (optional) - experiment directory override; absent = use `.chaos/experiment.json`.

## Pre-Execution Checks

1. Resolve the active experiment: read `.chaos/experiment.json` -> `directory`; if the user passed `{{ experiment }}`, use it and update the pointer. If neither exists, STOP with: "Run chaos-specify first (or pass an experiment directory)."
2. Load `spec.md` and `hypotheses.md` (both REQUIRED - if missing, direct to the stage that writes them).
3. Load `.chaos/constitution.md` - REQUIRED at this stage. If missing, STOP and direct to chaos-constitution.
4. Tool policy: prefer `oc`, fall back to `kubectl` if `oc` is absent (`command -v oc || command -v kubectl`). Prefer local `krknctl`; if absent, fall back to the public Quay API (below). Always pass kubeconfig explicitly (`--kubeconfig ~/.kube/config` / `-v ~/.kube/config:/home/krkn/.kube/config:Z`), overridable by the user.

## Execution Steps

1. Resolve the active experiment; load spec.md, hypotheses.md, and `.chaos/constitution.md` (REQUIRED - stop if missing).
2. **Constitution Check gate**: build a table of each hypothesis x constitution principles (I blast radius, II serial execution, III recovery verification, IV approval gate, V observability, plus Environment Constraints). Principles I-IV are NON-NEGOTIABLE - a hypothesis violating any of them cannot be planned. Any violation -> ERROR and STOP: violations cannot proceed to planning. Suggest moving the violating hypothesis to Rejected Hypotheses in hypotheses.md and re-running chaos-plan.
3. **Resolve targets - catalog + live discovery.** Start from this embedded catalog (verified against krkn upstream `scenarios/openshift/`):

   | Component | Namespace | Label selector | Typical failure modes | krkn scenario tags |
   |---|---|---|---|---|
   | etcd | `openshift-etcd` | `k8s-app=etcd` | pod kill (quorum-safe), container kill | `pod-scenarios`, `container-scenarios` |
   | kube-apiserver | `openshift-kube-apiserver` | `app=openshift-kube-apiserver` | pod kill | `pod-scenarios` |
   | openshift-apiserver | `openshift-apiserver` | `app=openshift-apiserver-a` | pod kill | `pod-scenarios` |
   | ovn-kubernetes (SDN) | `openshift-ovn-kubernetes` | `app=ovnkube-node` | pod kill, container kill (`ovn-controller`), network chaos on pods | `pod-scenarios`, `container-scenarios`, `pod-network-chaos` |
   | monitoring (prometheus) | `openshift-monitoring` | `app=prometheus` | pod kill | `pod-scenarios` |
   | ingress / router | `openshift-ingress` | (namespace-level) | service disruption, app outage | `service-disruption-scenarios`, `application-outages` |
   | any app component | any namespace | `pod_selector` / labels | app outage (Ingress/Egress block), pod kill, PVC fill | `application-outages`, `pod-scenarios`, `pvc-scenarios` |

   Common namespaces for live label discovery (labels NOT pre-verified - MUST discover): `openshift-console`, `openshift-authentication`, `openshift-image-registry`, `openshift-ingress-operator`, `openshift-network-diagnostics`, `openshift-machine-api`, `openshift-kube-controller-manager`, `openshift-kube-scheduler`, `openshift-cluster-version`, `openshift-sdn`.
   For any component not in the catalog, or to confirm a catalog row: run live discovery (`oc get ns`, `oc get pods -n <ns> --show-labels`, `oc get deploy -n <ns> -o wide`). If there is no cluster access, use the catalog values and mark the plan row `unverified - confirm on cluster`. NEVER fabricate selectors.
4. Map each hypothesis to a krkn scenario using the intent-to-tag table:

   | User Intent | Scenario Tag |
   |---|---|
   | Kill/disrupt pods | `pod-scenarios` |
   | Kill/disrupt containers | `container-scenarios` |
   | Drain/restart/stop nodes | `node-scenarios` |
   | Bare metal node operations | `node-scenarios-bm` |
   | CPU stress/pressure | `node-cpu-hog` |
   | Memory stress/pressure | `node-memory-hog` |
   | I/O stress/pressure | `node-io-hog` |
   | Network latency/loss/bandwidth on nodes | `network-chaos` |
   | Network disruption on pods | `pod-network-chaos` |
   | Network filtering on nodes | `node-network-filter` |
   | Network filtering on pods | `pod-network-filter` |
   | SYN flood attack | `syn-flood` |
   | Time/clock skew (node-level only, requires NTP disabled; the pod branch is display-only `date --date`, no real skew) | `time-scenarios` |
   | Application outage | `application-outages` |
   | Service disruption | `service-disruption-scenarios` |
   | Service hijacking | `service-hijacking` |
   | PVC/storage fill | `pvc-scenarios` |
   | Power outage / cluster shutdown | `power-outages` |
   | Availability zone failure | `zone-outages` |
   | KubeVirt VM outage | `kubevirt-outage` |

5. **Ground parameters in live metadata** (krkn-scenario steps 2-3): `command -v krknctl` -> `krknctl list available` -> for each chosen tag `krknctl describe <tag>` (own flags, Required/Default) + `krknctl run <tag> --help` (merged flag list). If krknctl is absent, fall back to the Quay API:
   - tag list: `curl -sL "https://quay.io/api/v1/repository/krkn-chaos/krkn-hub/tag/?onlyActiveTags=true&limit=100&page=1"` (find the tag's `manifest_digest`)
   - manifest: `curl -sL "https://quay.io/api/v1/repository/krkn-chaos/krkn-hub/manifest/<DIGEST>"` (layer commands contain `LABEL krknctl.input_fields=[...]` - field `name` = krknctl flag, `variable` = docker env var, plus `type`, `default`, `required`, `allowed_values`)
   Only surface global flags (`--cerberus-enabled`, `--iterations`, `--daemon-mode`, `--wait-duration`, `--capture-metrics`, `--enable-alerts`, `--telemetry-enabled`, `--enable-es`) when the plan implies monitoring or repeats. Validate enum values against `allowed_values` / `--help` choices; on an invalid value, tell the user what IS allowed instead of generating a broken command.
   Beyond flag NAMES, validate flag SEMANTICS against the scenario's actual behavior (upstream krkn plugin source at `https://github.com/krkn-chaos/krkn`, or krkn docs) before committing a parameter set. Checks that MUST be run:
   - **Selection semantics**: does a selector-style flag (label selector, namespace regex) match exactly the intended targets, or every matching object in scope? If the scenario loops over all matches (e.g. time-scenarios pod branch sweeps every pod matching namespace+label-selector), constrain blast radius with an explicit object-name list (`--object-names "[<name>]"`) or pick a scenario with a disruption-count knob.
   - **Rollback semantics**: check the `krknctl.has_rollback` label - if `false`, the tool never undoes the fault; the plan's recovery verification MUST include the manual recovery step (e.g. `oc delete pod` for a static pod) instead of assuming the scenario self-restores.
   - **Injection reality**: verify the injected action actually causes the hypothesized fault (e.g. the time-scenarios pod branch execs `date --date ...` - display-only, no `--set` - so no real clock skew occurs). If the injection is vacuous, say so in the plan and mark the test as a tooling exercise, or reject the hypothesis for "no real krkn support for this fault".
   - **Verify commands**: any oc/kubectl verification command must be checked against actual output columns/format (e.g. `oc get co` columns are NAME VERSION AVAILABLE PROGRESSING DEGRADED - the AVAILABLE check is `$3`, not `$2`).
6. **Fill per-hypothesis parameters** using the ask-before-generate classification: required-and-missing -> MUST ask (grouped, once, before writing the plan); optional-but-important (blast radius, counts, durations) -> ask; safe defaults -> use silently and record their source.
7. **SLO grounding and monitoring.** Read `hypotheses.md` `## SLO Monitoring` (recorded by chaos-breakdown: `enabled` | `declined` | `undecided`). If the section is missing or `undecided`, ask now, once, using the same questions as chaos-breakdown (monitor SLOs and compute resilience scores? yes / no / not sure). `declined` -> record `SLO monitoring: declined` in the plan, skip this step, and anchor sweeps on SS thresholds and component timeouts only. Otherwise:
   - **Find Prometheus.** On OpenShift: `oc -n openshift-monitoring get route prometheus-k8s -o jsonpath='{.spec.host}'` plus token `oc whoami -t` (or `oc create token` / a service account if the user prefers); check `https://<host>/api/v1/status/buildinfo`. If it cannot be reached or there is no cluster access, mark every SLO query `unverified - confirm on cluster` and say so in the plan; NEVER fabricate metric names or baselines.
   - **Discover what is available**, not what is assumed: `/api/v1/targets` (is the component's job scraped and `up`?), `/api/v1/label/__name__/values` filtered by component prefix (e.g. `etcd_`, `apiserver_`, `haproxy_`, `ovnkube_`, `kube_pod_`, `container_`), and `/api/v1/metadata?metric=<name>` for type/help. Every candidate PromQL MUST be run as an instant query: empty result -> reject or fix; non-empty -> record the baseline value.
   - **Starter candidates** (verify each against live Prometheus before use; they are NOT guaranteed present):

     | Component | Indicator | Candidate PromQL |
     |---|---|---|
     | etcd | has leader | `min(etcd_server_has_leader)` |
     | etcd | WAL fsync p99 | `histogram_quantile(0.99, sum by (le) (rate(etcd_disk_wal_fsync_duration_seconds_bucket[5m])))` |
     | etcd | leader churn | `increase(etcd_server_leader_changes_seen_total[10m])` |
     | kube-apiserver | error ratio | `sum(rate(apiserver_request_total{code=~"5.."}[5m])) / sum(rate(apiserver_request_total[5m]))` |
     | kube-apiserver | request p99 (non-watch) | `histogram_quantile(0.99, sum by (le) (rate(apiserver_request_duration_seconds_bucket{verb!~"WATCH\|CONNECT"}[5m])))` |
     | any workload | ready replicas | `kube_deployment_status_replicas_available{namespace="<ns>"}` |
     | any workload | restarts | `increase(kube_pod_container_status_restarts_total{namespace="<ns>"}[10m])` |
     | any workload | CPU / memory saturation | `rate(container_cpu_usage_seconds_total{namespace="<ns>"}[5m])`, `container_memory_working_set_bytes{namespace="<ns>"}` |
     | ingress | 5xx ratio | `sum(rate(haproxy_backend_http_responses_total{code="5xx"}[5m])) / sum(rate(haproxy_backend_http_responses_total[5m]))` |

   - **Guide the user when unsure** (one grouped batch, each question with a recommended default): what does a consumer of this component notice first (availability, latency, errors, freshness)? What degradation is acceptable DURING the fault and for how long? What error rate / p99 is the budget? What is the recovery objective? Then propose 3-5 SLOs from the discovered metrics with thresholds derived from the measured baseline (e.g. warning = 2x baseline or the stated budget, critical = the user's SLO target) and let the user accept or edit. Prefer few, meaningful SLOs (availability, latency, errors, saturation, recovery time) over many.
   - **Resilience score** (define in the plan so it is deterministic): per SLO `met = 1`, `warning only = 0.5`, `breached = 0`; score = `100 * sum(weight_i * met_i) / sum(weight_i)`, weights default 3 for availability/correctness SLOs and 1 otherwise (user-overridable). Also record a target score (default 80, ask). Per-point scores feed the sweep: DEGRADED = a warning threshold crossed, BROKEN = a critical SLO breached.
   - **Wire it into krkn.** Generate `experiments/NNN-slug/slo/alerts.yaml` (krkn alert profile: one entry per SLO with `expr`, `description`, `severity` - `warning` for the DEGRADED threshold, `critical` for BROKEN; a critical alert firing makes krkn exit 2) and `experiments/NNN-slug/slo/metrics.yaml` (metrics profile of the same queries so values are captured over the run). Check both file formats against upstream krkn (`config/alerts.yaml`, `config/metrics-aggregated.yaml` at `https://github.com/krkn-chaos/krkn`). Take the exact flag names (`--enable-alerts`, `--capture-metrics`, and the flags that point at the profile files) from `krknctl run <tag> --help` / `krknctl describe`; do not assume them. Profile paths are file-type parameters (mount/encode rules in chaos-tests). SLOs krkn cannot express are still evaluated by chaos-execute through the Prometheus HTTP API.
8. **Sweep design (degradation and break points).** For every hypothesis whose failure has a graded intensity, do NOT plan a single fixed-value injection - plan a **sweep**: an ascending series of realistic intensity points that finds where the application starts to degrade and where it breaks, and records the first point at which each bug appears. A fixed value only answers "does it survive X"; a sweep answers "at what X does it stop surviving, and how does it fail on the way".
   - **Sweepable dimensions** (apply every one that fits the component; skip with a stated reason, never silently):

     | Dimension | Scenario tag | Default sweep points (ascending) | Env var |
     |---|---|---|---|
     | Network latency | `network-chaos`, `pod-network-chaos` | 50, 100, 250, 500, 1000, 2000 ms | `CHAOS_SWEEP_LATENCY_MS` |
     | Packet loss | `network-chaos`, `pod-network-chaos` | 1, 2, 5, 10, 20, 40 % | `CHAOS_SWEEP_PACKET_LOSS_PCT` |
     | Bandwidth cap (descending severity) | `network-chaos`, `pod-network-chaos` | 100, 50, 10, 1, 0.5 Mbit | `CHAOS_SWEEP_BANDWIDTH_MBIT` |
     | CPU hog | `node-cpu-hog` | 25, 50, 75, 90, 100 % load | `CHAOS_SWEEP_CPU_PCT` |
     | Memory hog | `node-memory-hog` | 25, 50, 75, 90 % of memory | `CHAOS_SWEEP_MEMORY_PCT` |
     | I/O hog | `node-io-hog` | 1, 2, 4, 8 workers / increasing write size | `CHAOS_SWEEP_IO_WORKERS` |
     | Storage fill | `pvc-scenarios` | 50, 70, 85, 95 % | `CHAOS_SWEEP_PVC_FILL_PCT` |
     | Fault duration | any timed scenario | 15, 30, 60, 120, 300 s | `CHAOS_SWEEP_DURATION_S` |
     | Disruption count / intensity (pods killed, SYN-flood rate, clock skew) | `pod-scenarios`, `syn-flood`, `time-scenarios` | derive from replica math / spec; ascending | `CHAOS_SWEEP_<DIM>` |

     Also consider combined sweeps (e.g. latency x packet loss) as P3 only - serial, one axis varied at a time unless the user asks otherwise.
   - **Realistic points, not arbitrary ones.** Anchor the points on the system under test: include at least one point clearly below any known timeout/SLO (expected clean), points bracketing it (expected degraded - slower, retries, leader re-elections, alerts), and at least one beyond it (expected break). Take anchors from `spec.md` SS thresholds, component timeouts discovered live (e.g. etcd heartbeat/election timeouts, probe `timeoutSeconds`, client timeouts), and the catalog. The defaults in the table above are starting points only - adjust and record the rationale per hypothesis.
   - **Ground each dimension in metadata.** The krkn flag that carries the value MUST come from `krknctl describe` / Quay `input_fields` (step 5); validate each sweep point against the flag's `type` and `allowed_values`. If the scenario has no knob for a dimension, mark it `not sweepable - no krkn flag` rather than inventing one.
   - **Env-driven values.** Sweep points are overridable per environment (dev vs staging vs prod-like) through the env var in the table: a comma-separated ascending list, e.g. `CHAOS_SWEEP_LATENCY_MS=100,500,1500`. Precedence: env var > plan default. Optional `CHAOS_SWEEP_MAX_<DIM>` caps the highest point. The plan records the default list, its rationale, and the env var name; chaos-execute resolves the effective list at run time and shows it before the first injection.
   - **Safety bounds.** Every sweep point is a separate injection and MUST pass the constitution check (blast radius, serial execution, approval gate, forbidden actions) on its own, including the HIGHEST point. Drop or cap any point that would violate a principle (e.g. 100 % loss on the only etcd network path) and record the cap. Each point must have its own recovery verification before the next point runs.
   - **Stop rule.** Default: stop ascending at the first BREAK point (steady state not held during, or not recovered within the window), record it as the break point, and ask the user before going further. Define per hypothesis what counts as DEGRADED (SS held but a latency/error/recovery metric crossed its warning threshold) versus BROKEN (SS violated or no recovery). When SLO monitoring is enabled, DEGRADED = an SLO warning threshold crossed and BROKEN = a critical SLO breached, and the sweep points are anchored on those SLO thresholds.
9. Write `experiments/NNN-slug/plan.md`:


```markdown
# Chaos Test Plan: [TITLE]

## Constitution Check
[GATE result: PASS, or table of violations -> hypotheses moved to Rejected]

## Technical Context
- krknctl: [installed version | absent -> Quay fallback]
- Cluster access: [oc logged in as ... | none - catalog values marked unverified]
- Execution engine: krknctl (primary), krkn-hub docker (fallback)

## SLO Monitoring
[`declined` | table: | SLO-ID | indicator | PromQL | baseline | warning (DEGRADED) | critical (BROKEN) | weight | hypotheses | verified (live | unverified) |; Prometheus endpoint + auth method; krkn flags and profile files (`slo/alerts.yaml`, `slo/metrics.yaml`) with source; resilience score formula and target]

## Scenario Mapping
| Hypothesis | Scenario tag | Why | Metadata source |
|---|---|---|---|
| H-001 | pod-scenarios | ... | krknctl describe |

## Test Design
### H-001 -> pod-scenarios
- **Target resolution**: [catalog row | live oc output]
- **Parameters**: | flag | value | source (user / krknctl default / catalog) |
- **Sweep** (omit only with a stated reason): | dimension | krkn flag | env var | default points | effective-points rule | anchor (SLO / timeout the points bracket) | DEGRADED threshold | BROKEN criterion | highest-point blast-radius check |
- **SLOs**: [SLO-IDs evaluated for this hypothesis | n/a]
- **Blast radius check**: [math vs constitution principle I]
- **Recovery verification**: [commands + window]
- **Abort condition**: [what stops the experiment]
```

## Completion Report

Report: experiment directory, Constitution Check result, per-hypothesis scenario mapping with metadata source (krknctl vs Quay manifest vs catalog), parameters with their provenance, blast-radius check results, and recovery verification design.

## Done When

- [ ] Constitution Check gate run; violations errored (not planned around)
- [ ] Every surviving hypothesis has a scenario tag grounded in fetched metadata
- [ ] Every parameter has a source (user / krknctl default / catalog) - nothing guessed
- [ ] Blast-radius check per hypothesis (math vs constitution principle I)
- [ ] Every graded-intensity hypothesis has a sweep (latency, packet loss, hog, etc. as applicable) with realistic points anchored on SLOs/timeouts, an env var override, DEGRADED/BROKEN criteria, and the highest point constitution-checked
- [ ] SLO decision recorded (enabled / declined); when enabled: each SLO query verified on live Prometheus (or marked unverified) with baseline, warning/critical thresholds and weight, `slo/alerts.yaml` + `slo/metrics.yaml` generated, flags grounded in krknctl metadata, resilience score formula and target set
- [ ] Recovery verification commands + window per hypothesis
- [ ] Catalog-derived targets marked `unverified - confirm on cluster` when no cluster access

## Next Step

Hand off to **chaos-tests** to compile the plan into the executable, checkbox-tracked test list.
