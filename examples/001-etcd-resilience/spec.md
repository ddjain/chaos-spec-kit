# Chaos Experiment Spec: etcd Member Loss Resilience

**Experiment**: `001-etcd-resilience` | **Created**: 2026-10-22 | **Status**: Draft
**Input**: User description: "Verify the cluster tolerates loss of a single etcd member and recovers within 2 minutes."

## Problem Statement
OpenShift stores all cluster state in etcd, a 3-member quorum-based cluster running as static pods in `openshift-etcd`. We need confidence that the sudden loss of any single member (pod kill or container crash) does not lose quorum, does not take the API server offline, and that the member returns to a healthy, serving state within 2 minutes. This experiment measures both the during-fault behavior (quorum and API availability hold) and the recovery time after a single-member failure.

## System Under Test
- **Component(s)**: etcd (cluster key-value store), indirectly the Kubernetes API server that depends on it
- **Scope**: namespace `openshift-etcd`, label selector `k8s-app=etcd` (3 static pods, one per control-plane node)
- **Environment**: openshift, staging, kubeconfig `~/.kube/config`

## Steady State
Observable, checkable properties that define "healthy" for the SUT. Each MUST include a concrete verify command.
- **SS-001**: 3 etcd member pods, all Ready — verify: `oc get pods -n openshift-etcd -l k8s-app=etcd --no-headers | wc -l` → `3` (label-scoped: a namespace-wide count also counts installer, revision-pruner, and etcd-guard pods on 4.12+) and `oc wait --for=condition=Ready pod -l k8s-app=etcd -n openshift-etcd --timeout=10s` → exit 0, all 3 pods `condition met` (exit 1/timeout = not all Ready; a bounded timeout keeps the check from hanging forever)
- **SS-002**: etcd cluster operator healthy — verify: `oc get co etcd` → `Available=True`, `Progressing=False`, `Degraded=False`
- **SS-003**: no cluster operator unavailable — verify: `oc get co --no-headers | awk '$3!="True"' | wc -l` → `0` (columns are NAME VERSION AVAILABLE PROGRESSING DEGRADED; `$3` is AVAILABLE)

## Success Criteria
- **SC-001**: Steady state holds during injection or recovers within 120 seconds: after killing a single etcd member, SS-001/SS-002/SS-003 all pass again within 120 s of the kill.
- **SC-002**: No test exits non-zero; all recovery checks pass. Quorum is never lost (2 of 3 members always serving).

## Out of Scope
- Loss of 2 or more etcd members simultaneously (quorum loss — forbidden by the chaos constitution, see Rejected Hypotheses)
- Control-plane node failures (node stop/drain) — node-level faults are a separate experiment
- Container/node clock skew on etcd — no krkn scenario can inject it (see Rejected Hypotheses; pod branch of time-scenarios is display-only, node branch requires NTP disabled)
- etcd disk I/O and storage-latency stress (krkn `node-io-hog` on masters)
- Backup/restore procedures (etcd snapshot testing)

## Assumptions
- Staging cluster with 3 control-plane nodes, one etcd member each (standard OpenShift topology); replica count confirmed by SS-001 before any injection
- The user running the experiment has `cluster-admin` on the staging cluster via `~/.kube/config`
- No Cerberus deployed; recovery verification relies on SS commands (oc) polled by chaos-execute
- `oc` is installed on the runner (`kubectl` fallback acceptable); krknctl may be absent — docker fallback to `quay.io/krkn-chaos/krkn-hub` is acceptable

## Clarifications
### Session 2026-10-22
- Q: Is the 2-minute recovery window measured from pod kill to all 3 members Ready (SS-001), or to etcd operator Available=True (SS-002)? → A: To all 3 members Ready and serving (SS-001); operator Available=True (SS-002) may trail slightly but must also return within the same 120 s window.
