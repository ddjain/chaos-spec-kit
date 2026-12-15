# chaos-spec-kit User Guide

A hands-on walkthrough of the chaos-spec-kit workflow. Every sample below is real content from [`examples/001-etcd-resilience/`](../examples/001-etcd-resilience/) — you can read those files alongside this guide to see the finished artifacts.

The kit is seven prompt-only skills. You talk to them in plain language (or name the skill explicitly); each one writes a reviewable markdown artifact into your repo and hands off to the next. Nothing destructive runs until the final stage, and even then only after you say yes.

```mermaid
flowchart LR
    A[chaos-specify] --> CL[chaos-clarify] --> B[chaos-breakdown] --> C[chaos-constitution] --> D[chaos-plan] --> E[chaos-tests] --> F[chaos-execute]
```

## Before you start

| Stage | Cluster access | krknctl / docker | Notes |
|---|---|---|---|
| specify, clarify, breakdown, constitution | not needed | not needed | fully offline |
| plan | optional | optional (Quay metadata fetched over network) | no cluster → catalog values marked `unverified — confirm on cluster` |
| tests | not needed | not needed | compiles plan.md into a checklist |
| execute | **required** (`oc`/`kubectl`) | krknctl preferred, docker fallback | every destructive command needs your in-session yes |

One-time setup: none. There is no CLI to install — the skills create `experiments/` and `.chaos/` in your repo on first use.

## Your first experiment

The running example: *"Verify the cluster tolerates loss of a single etcd member and recovers within 2 minutes."*

### 0. (optional, but do it) Ratify the constitution

Invoke **chaos-constitution** before your first experiment. It interviews you once (max 6 questions, each with a recommended default) and writes `.chaos/constitution.md` — the project-level safety rules every later stage re-checks:

> ```markdown
> ### I. Blast Radius Control (NON-NEGOTIABLE)
> Never kill more than N-1 replicas of any quorum-based component (etcd, apiservers) where N is the current healthy replica count. `kill`/`instance_count` MUST be 1 unless the user explicitly justifies a higher value in the plan. Chaos targets exactly one namespace/component per test.
> ```

You only do this once per repo. To change a rule later: `chaos-constitution amend: "principle V"` — it modifies only the named section and bumps the version.

If you skip it, chaos-specify warns you, and both chaos-plan and chaos-execute refuse to run until it exists.

### 1. State the problem — chaos-specify

```text
chaos-specify problem: "Verify the cluster tolerates loss of a single etcd
member and recovers within 2 minutes."
```

What happens:
- If the problem statement has a load-bearing gap (e.g. which namespace), it asks up to 3 grouped questions first — it never guesses.
- It creates `experiments/001-etcd-resilience/` (next free number, ≤4-word slug).
- It writes `.chaos/experiment.json`, the active-experiment pointer every later skill reads.
- It writes `spec.md` — the contract for the whole experiment:

> ```markdown
> ## Steady State
> - **SS-001**: 3 etcd member pods, all Ready — verify: `oc get pods -n openshift-etcd -l k8s-app=etcd --no-headers | wc -l` → `3` and `oc wait --for=condition=Ready pod -l k8s-app=etcd -n openshift-etcd --timeout=10s` → exit 0
> - **SS-002**: etcd cluster operator healthy — verify: `oc get co etcd` → `Available=True`
> - **SS-003**: no cluster operator unavailable — verify: `oc get co --no-headers | awk '$3!="True"' | wc -l` → `0`
>
> ## Success Criteria
> - **SC-001**: steady state holds during injection or recovers within 120 seconds
> ```

Note what makes a good steady-state check: label-scoped counts, bounded waits, exit codes — commands a later stage can run and trust.

### 2. Sharpen requirements — chaos-clarify

```text
chaos-clarify
```

One question at a time, max five per session, each with a recommended option:

> **Question:** How should the victim etcd member be selected for each single-member kill test?
> *Why it matters: it determines whether the test is repeatable and whether blast radius stays at one member.*
>
> | Option | Choice |
> |---|---|
> | 1 | Any one of the 3 pods by label `k8s-app=etcd`, krkn-chosen |
> | 2 | A specific pod by name, pinned in the plan |
>
> **Recommended:** Option 1 - matches the label-scoped selector and keeps the test generic across members.

Every answer is recorded durably in spec.md and never re-asked:

> ```markdown
> ## Clarifications
> ### Session 2026-10-22
> - Q: How should the victim etcd member be selected...? → A: Any one of the 3 member pods, selected by label `k8s-app=etcd` (krkn chooses the pod); no per-run manual pod name.
> ```

Re-invoke it any time before planning (`chaos-clarify topic: "recovery window"` focuses one dimension). chaos-breakdown routes through it automatically if it finds unresolved ambiguity.

### 3. Break the problem into failure hypotheses — chaos-breakdown

```text
chaos-breakdown
```

Writes `hypotheses.md` — concrete, prioritized, independently testable failure statements:

> ```markdown
> ### H-001 [P1] Single etcd member pod loss
> - **Hypothesis**: IF one etcd pod is killed ON one member of `openshift-etcd`/`k8s-app=etcd` THEN SS-001/SS-002/SS-003 recovers within 120 s
> - **Blast radius**: Low — 3 members, kill 1 → 2 of 3 survive; quorum is 2, so quorum is preserved
> ```

The blast-radius math is mandatory on every hypothesis — it is what the constitution gate checks later. Anything unsafe lands under **Rejected Hypotheses** with the reason cited, never silently dropped:

> - Kill 2 etcd member pods simultaneously — violates Constitution principle I: 3 members, killing 2 leaves 1 surviving member < quorum 2.
> - Clock skew on an etcd member — no krkn support for this fault (verified against upstream plugin source: pod branch is display-only, node branch requires NTP disabled).

The rejection list is a feature, not noise: it records what you considered and why you didn't test it.

### 4. Map hypotheses to krkn scenarios — chaos-plan

```text
chaos-plan
```

Gate first: every hypothesis is checked against the constitution; a violation errors out instead of being planned. Then each surviving hypothesis gets a scenario tag and grounded parameters:

> ```markdown
> ### H-001 → pod-scenarios
> | flag | value | source |
> |---|---|---|
> | `--namespace` | `openshift-etcd` | catalog |
> | `--pod-label` | `k8s-app=etcd` | catalog |
> | `--disruption-count` | `1` | user (constitution principle I) |
> | `--expected-recovery-time` | `120` | user (spec SC-001) |
> ```

Every parameter carries a source (user / krknctl default / manifest / catalog). Flag names are never guessed — they come from live metadata (`krknctl describe`, or the Quay manifest's `krknctl.input_fields` labels when krknctl is absent). If you have no cluster access, targets are marked `unverified — confirm on cluster` and confirmed at execution pre-flight instead.

**Sweeps.** Graded faults (network latency, packet loss, bandwidth, cpu/memory/io hog, storage fill, fault duration) are planned as an ascending sweep, not a single value, to find where the app degrades and where it breaks. Points are anchored on your SLOs/timeouts and overridable per environment:

```bash
CHAOS_SWEEP_LATENCY_MS=100,500,1500 \
CHAOS_SWEEP_PACKET_LOSS_PCT=2,5,10 \
CHAOS_SWEEP_CPU_PCT=50,90 \
chaos-execute
```

Each point is a separate serial injection with its own approval and recovery check. The sweep stops at the first BROKEN point; `summary.md` reports last good, first degraded, and break point, and each bug records the point where it first appeared.

**SLOs and resilience score.** During breakdown/plan the agent asks whether you want SLO monitoring and a resilience score. If you say yes but are not sure what to measure, it looks at the components under test, checks what Prometheus actually exposes, and walks you through a few questions (what do consumers notice first, how much degradation is acceptable, what is the error/latency budget, how fast must it recover) before proposing 3-5 SLOs with thresholds taken from the measured baseline. Every query is verified against live Prometheus. The SLOs become a krkn alert profile and metrics profile (`slo/alerts.yaml`, `slo/metrics.yaml`) passed to `krknctl run`, and warning/critical thresholds define DEGRADED/BROKEN for sweeps. `chaos-execute` evaluates each SLO directly through the Prometheus API and reports a score from 0 to 100 per run and per sweep point.

### 5. Compile the executable checklist — chaos-tests

```text
chaos-tests
```

Writes `tests.md` — one checkbox per test, Pre/Run/Post around every command:

> ```markdown
> - [ ] T003 [H-001] Kill exactly one etcd member pod and verify quorum holds
>   - **Pre**: SS-001 (label-scoped count → 3, `oc wait` Ready), SS-002, SS-003
>   - **Run (krknctl)**:
>     ```bash
>     krknctl run pod-scenarios \
>       --namespace openshift-etcd \
>       --pod-label k8s-app=etcd \
>       --disruption-count 1 \
>       --expected-recovery-time 120 \
>       --kubeconfig ~/.kube/config
>     ```
>   - **Post**: poll every 15 s up to 120 s — SS-001 back to 3 Ready
>   - **Expected exit code**: 0
>   - **Blast radius**: Low — 3 members, kill 1 → quorum (2) preserved
> ```

No new commands are invented at this stage — everything traces back to plan.md. A docker fallback block appears per test only where the env-var mapping was actually fetched from metadata.

### 6. Run it — chaos-execute

```text
chaos-execute
```

The only stage that touches your cluster. Pre-flight first (T001 steady state MUST pass — the skill refuses to inject chaos into an unhealthy cluster), then the one-by-one loop:

> ```text
> Run T003 now? This will kill exactly one of the three etcd member pods
> in openshift-etcd. Quorum (2 of 3) is preserved; the kubelet recreates
> the static pod on the same node. (yes/no)
> ```

Anything but an explicit yes skips the test (recorded SKIPPED). After each run: recovery checks polled to the declared window, then the outcome appended to `results.md` and the checkbox marked:

> ```markdown
> ## T003 [H-001] Single etcd member pod loss — PASS
> - **Exit code**: 0 | **Started**: 14:02:11 | **Duration**: 47 s
> - **Pre-checks**: SS-001/SS-002/SS-003 all pass
> - **Post-checks**: recovery verified after 38 s
> ```

On FAIL or non-recovery the loop stops and asks you — the constitution default is stop. To run (or re-run) one test: `chaos-execute test: "T003"`.

Exit-code contract: 0 success; 1 scenario failure; 2 critical alerts fired; 3+ health-check failure.

## Running more experiments

Just run chaos-specify again with a new problem. It numbers the next directory (`experiments/002-ingress-disruption/`, …) and repoints `.chaos/experiment.json`. All later skills operate on the active experiment. To switch back:

```text
chaos-plan experiment: "experiments/001-etcd-resilience"
```

If the pointer is missing, every stage stops with `Run chaos-specify first (or pass an experiment directory).` — recover by passing the `experiment` argument.

## What you end up with

```
.chaos/
  constitution.md              # safety rules (one per repo)
  experiment.json              # active-experiment pointer
experiments/001-etcd-resilience/
  spec.md                      # problem, steady state, success criteria
  hypotheses.md                # prioritized IF-ON-THEN hypotheses + rejections
  plan.md                      # constitution check + scenario mapping
  tests.md                     # checklist index linking each test folder
  tests/T003-etcd-pod-loss/
    spec.md                    # what/blast radius/prereqs/steps/expected result
    runs/run-001/report.md     # per-run report (+ artifacts/ it links to)
    summary.md                 # scenario summary across all runs
    bugs/BUG-001.md            # bug report (only on failure)
  results.md                   # per-run outcomes + summary (written at execute)
```

Everything is plain markdown — reviewable in PRs, diffable across reruns, and safe to commit.

## Troubleshooting

| Situation | What happens / what to do |
|---|---|
| No cluster access at plan time | Plan proceeds from the embedded catalog; target rows are marked `unverified — confirm on cluster` and verified at execution pre-flight |
| krknctl not installed | Skills fall back to Quay manifest metadata for flags/env vars; execution uses the docker fallback (`quay.io/krkn-chaos/krkn-hub:<tag>`) |
| Quay `api/v1` manifest endpoint returns 401 | Skills degrade to the anonymous v2 registry API, which carries the same `krknctl.input_fields` labels; if neither works, the docker block is omitted with a note — never invented |
| Steady state fails at T001 | chaos-execute STOPs — chaos is never injected into an unhealthy cluster; fix the cluster, re-run |
| A test FAILs mid-run | The loop stops, shows the abort condition, and asks whether to continue (constitution default: stop) |
| Hypothesis violates the constitution | chaos-plan errors at the Constitution Check gate; move it to Rejected Hypotheses in hypotheses.md and re-run |
| `experiment.json` missing | Stages stop with a pointer back to chaos-specify; recover via the `experiment` argument |
| Want to change a safety rule | `chaos-constitution amend: "<principle>"` — named-section edit, version bump, everything else untouched |

## Where to go next

- [`examples/001-etcd-resilience/`](../examples/001-etcd-resilience/) — the complete worked example this guide quotes
- [README.md](../README.md) — install, workflow diagram, safety model
