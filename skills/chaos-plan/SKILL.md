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
7. Write `experiments/NNN-slug/plan.md`:

```markdown
# Chaos Test Plan: [TITLE]

## Constitution Check
[GATE result: PASS, or table of violations -> hypotheses moved to Rejected]

## Technical Context
- krknctl: [installed version | absent -> Quay fallback]
- Cluster access: [oc logged in as ... | none - catalog values marked unverified]
- Execution engine: krknctl (primary), krkn-hub docker (fallback)

## Scenario Mapping
| Hypothesis | Scenario tag | Why | Metadata source |
|---|---|---|---|
| H-001 | pod-scenarios | ... | krknctl describe |

## Test Design
### H-001 -> pod-scenarios
- **Target resolution**: [catalog row | live oc output]
- **Parameters**: | flag | value | source (user / krknctl default / catalog) |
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
- [ ] Recovery verification commands + window per hypothesis
- [ ] Catalog-derived targets marked `unverified - confirm on cluster` when no cluster access

## Next Step

Hand off to **chaos-tests** to compile the plan into the executable, checkbox-tracked test list.
