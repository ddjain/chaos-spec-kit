# Chaos Tests: etcd Member Loss Resilience

**Input**: plan.md | **Format**: `[ID] [Hypothesis] Description`

> Metadata provenance: all flags, defaults, and docker env-var mappings below come from the Quay `krknctl.input_fields` manifest labels for krkn-hub v5.2.12 (fetched 2026-10-22). Targets are catalog-derived and marked `unverified — confirm on cluster` — chaos-execute must confirm labels via `oc get pods -n openshift-etcd --show-labels` in T002/pre-checks.

## Phase 1: Pre-flight
- [ ] T001 Verify steady state: run all SS commands from spec.md; all MUST pass
  - `oc get pods -n openshift-etcd -l k8s-app=etcd --no-headers | wc -l` → `3` (label-scoped count)
  - `oc wait --for=condition=Ready pod -l k8s-app=etcd -n openshift-etcd --timeout=10s` → exit 0, all 3 pods `condition met`
  - `oc get co etcd` → `Available=True`, `Progressing=False`, `Degraded=False`
  - `oc get co --no-headers | awk '$3!="True"' | wc -l` → `0`
- [ ] T002 Verify prerequisites: `command -v krknctl` (or docker fallback), `oc whoami`, kubeconfig reachable
  - `command -v krknctl || echo "krknctl absent — docker fallback"`
  - `oc whoami` (fallback: `kubectl auth whoami`); `ls -la ~/.kube/config`
  - Confirm target labels: `oc get pods -n openshift-etcd --show-labels` (expect `k8s-app=etcd` on 3 pods)

## Phase 2: Execution (one test per hypothesis, priority order)
- [ ] T003 [H-001] Kill exactly one etcd member pod and verify quorum holds and the member returns within 120 s
  - **Pre**: SS-001 (label-scoped count → 3, `oc wait` Ready for all 3), SS-002 (`oc get co etcd` → Available=True), SS-003 (0 unavailable operators)
  - **Run (krknctl)**:
    ```bash
    krknctl run pod-scenarios \
      --namespace openshift-etcd \
      --pod-label k8s-app=etcd \
      --disruption-count 1 \
      --expected-recovery-time 120 \
      --kubeconfig ~/.kube/config
    ```
  - **Fallback (docker)**:
    ```bash
    docker run --name krkn-pod-scenarios \
      -e NAMESPACE=openshift-etcd \
      -e POD_LABEL=k8s-app=etcd \
      -e DISRUPTION_COUNT=1 \
      -e KILL_TIMEOUT=180 \
      -e EXPECTED_RECOVERY_TIME=120 \
      -e EXECUTION=serial \
      -v ~/.kube/config:/home/krkn/.kube/config:Z \
      quay.io/krkn-chaos/krkn-hub:pod-scenarios
    ```
  - **Post**: poll every 15 s up to 120 s — SS-001 back to 3 Ready (label-scoped count + `oc wait`); SS-002 Available=True; SS-003 → 0; recovery must complete within 120 s (SC-001)
  - **Expected exit code**: 0 (failures: 1 scenario, 2 critical alerts, 3+ health-check)
  - **Blast radius**: Low — 3 members, kill 1 → quorum (2) preserved
  - **Abort condition**: etcd operator Degraded=True for > 60 s during injection, or oc/API errors indicating quorum loss

- [ ] T004 [H-002] Kill the etcd container in one member pod and verify in-place container recovery within 60 s
  - **Pre**: SS-001 (3 Ready), SS-002 (Available=True), SS-003 (0 unavailable)
  - **Run (krknctl)**:
    ```bash
    krknctl run container-scenarios \
      --namespace openshift-etcd \
      --label-selector k8s-app=etcd \
      --container-name etcd \
      --disruption-count 1 \
      --expected-recovery-time 60 \
      --kubeconfig ~/.kube/config
    ```
  - **Fallback (docker)**:
    ```bash
    docker run --name krkn-container-scenarios \
      -e NAMESPACE=openshift-etcd \
      -e LABEL_SELECTOR=k8s-app=etcd \
      -e CONTAINER_NAME=etcd \
      -e DISRUPTION_COUNT=1 \
      -e EXPECTED_RECOVERY_TIME=60 \
      -v ~/.kube/config:/home/krkn/.kube/config:Z \
      quay.io/krkn-chaos/krkn-hub:container-scenarios
    ```
  - **Post**: poll every 15 s up to 60 s — SS-001 (pod Running, container restarts in place), SS-002 Available=True, SS-003 → 0
  - **Expected exit code**: 0 (failures: 1 scenario, 2 critical alerts, 3+ health-check)
  - **Blast radius**: Low — 1 container in 1 of 3 members; quorum preserved throughout
  - **Abort condition**: pod not Running after container kill, or SS-002 Degraded=True persisting > 60 s

## Phase 3: Wrap-up
- [ ] T005 Final steady-state check (all SS commands) and results summary written
  - Re-run all SS commands from T001; all must pass
  - Append summary table (`| Test | Hypothesis | Outcome | Exit code | Duration |`) and totals to `experiments/001-etcd-resilience/results.md`

> Note: the clock-skew hypothesis (H-003) was rejected at plan time — no krkn scenario injects a container-clock fault (pod branch display-only; node branch needs NTP off). See plan.md "H-003 → rejected at plan time" and hypotheses.md Rejected Hypotheses. No test was generated for it.
