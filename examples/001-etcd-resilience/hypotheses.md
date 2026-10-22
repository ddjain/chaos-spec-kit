# Failure Hypotheses: etcd Member Loss Resilience

**Input**: spec.md | **Constitution**: loaded (`.chaos/constitution.md` v1.0 — project-level file, lives outside the experiment directory)

## Hypothesis Format
IF <failure> ON <target> THEN <SS property> <holds during | recovers within N s>

### H-001 [P1] Single etcd member pod loss
- **Hypothesis**: IF one etcd pod is killed ON one member of `openshift-etcd`/`k8s-app=etcd` THEN SS-001/SS-002/SS-003 recovers within 120 s
- **Failure mode**: pod kill
- **Target**: namespace `openshift-etcd`, label selector `k8s-app=etcd`
- **Expected**: SS-002/SS-003 hold during injection (API server keeps serving off the surviving quorum); SS-001 recovers within 120 s (static pod recreated by the kubelet on the same node)
- **Blast radius**: Low — 3 members, kill 1 → 2 of 3 survive; quorum is 2, so quorum is preserved
- **Verification**: SS commands from spec.md before and after; poll SS-001 every 15 s up to 120 s

### H-002 [P2] etcd container crash inside a member pod
- **Hypothesis**: IF the `etcd` container is killed inside one member pod ON `openshift-etcd`/`k8s-app=etcd` THEN SS-001/SS-002/SS-003 recovers within 60 s
- **Failure mode**: container kill
- **Target**: namespace `openshift-etcd`, label selector `k8s-app=etcd`, container `etcd`
- **Expected**: SS-001 holds during injection (pod stays Running, container restarts in place); SS-002/SS-003 recovers within 60 s (container restart is faster than pod recreation)
- **Blast radius**: Low — 1 container in 1 of 3 members; quorum preserved (2 serving members throughout)
- **Verification**: SS commands before and after; poll SS-001/SS-002 every 15 s up to 60 s

## Rejected Hypotheses
- Kill 2 etcd member pods simultaneously — violates Constitution principle I (Blast Radius Control): 3 members, killing 2 leaves 1 surviving member < quorum 2, guaranteeing quorum loss and API server outage. Out of scope for this experiment (see spec.md Out of Scope).
- Stop a control-plane node hosting an etcd member — node-level fault, out of scope for this experiment (separate experiment via node-scenarios).
- Clock skew on an etcd member (container or node) — no krkn support for this fault (verified against upstream `krkn/scenario_plugins/time_actions/time_actions_scenario_plugin.py`): the pod branch execs `date --date 00-01-01` (display-only, no `--set` — no clock change, so the hypothesis would be vacuous and trivially pass, contrary to principle III's intent), and the node branch requires NTP disabled (standard OpenShift runs chronyd; the scenario logs "no effect, skipping") and targets the node, out of scope per spec.md. Revisit if krkn ships a real container-clock fault.
- Fill etcd PVs with I/O stress (`node-io-hog` on masters) — out of scope per spec.md; storage-latency testing deferred.

## Clarifications
### Session 2026-10-22
- Q: Is the 2-minute recovery window measured from pod kill to all 3 members Ready (SS-001), or to etcd operator Available=True (SS-002)? → A: To all 3 members Ready and serving (SS-001); operator Available=True (SS-002) may trail slightly but must also return within the same 120 s window.
