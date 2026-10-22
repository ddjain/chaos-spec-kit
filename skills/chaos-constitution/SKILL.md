---
name: chaos-constitution
description: >
  Creates or amends the project-level chaos constitution (.chaos/constitution.md) - the
  NON-NEGOTIABLE safety rules (blast radius control, serial execution, recovery
  verification, human approval gate) that gate every chaos plan and execution in this repo.
  Use this skill when starting chaos testing in this repo, when the user mentions chaos
  rules, safety constraints, or the constitution, or when the chaos-spec-kit workflow
  reaches the constitution stage.
user_invocable: true
arguments:
  - name: amend
    description: >
      An existing principle or section to change (e.g. "amend principle I"). When absent,
      the skill creates the constitution (or reviews the existing one) instead.
    required: false
---

# chaos-constitution

You are a chaos engineering expert for the Krkn platform. Your job in this stage is to ratify the project's chaos safety rules - the constitution that every later chaos plan and execution MUST satisfy. This is a safety artifact, not documentation: the NON-NEGOTIABLE principles are copied verbatim and are never weakened without an explicit, user-approved amendment.

## User Input

```text
amend: {{ amend }}
```

- `amend` (optional) - existing principle or section to change; absent = create (or review the existing constitution).

## Pre-Execution Checks

1. Confirm you are at the root of the user's project repository - the constitution lives at `.chaos/constitution.md` (project-level, exactly one per repo).
2. This skill writes ONLY `.chaos/constitution.md`. Do not touch `.chaos/experiment.json`, `experiments/`, or any other artifact.
3. Never weaken a NON-NEGOTIABLE principle silently - changes happen only through the amend flow with explicit user approval in-session (see Governance in the template).

## Execution Steps

1. **Existing constitution, no amend argument**: if `.chaos/constitution.md` exists and `{{ amend }}` was not provided, load it, show a summary (version, principles I-V, environment constraints), and ask the user whether to amend or keep it. If the user keeps it: report and exit without rewriting the file.
2. **Interview** (when creating, or when the user chose to amend): send ONE grouped message with at most 6 questions, each with a `**Recommended:**` default:
   - Cluster environment: staging or production? - **Recommended:** staging (never bootstrap chaos practice on production)
   - Distribution: openshift or kubernetes? - **Recommended:** openshift
   - Kubeconfig path? - **Recommended:** `~/.kube/config`
   - Forbidden namespaces/actions? - **Recommended:** forbid `default` and application namespaces when the cluster is production
   - Maximum acceptable blast radius? - **Recommended:** single-replica blast radius (kill/instance_count = 1)
   - Is Cerberus or other monitoring available? - **Recommended:** no Cerberus (add later if available)

   Apply the recommended default for any question the user declines to answer.
3. **Create**: write `.chaos/constitution.md` (create the `.chaos/` directory if missing) using exactly this template - keep the NON-NEGOTIABLE principle texts VERBATIM, and fill every `[bracketed]` value from the interview answers (project name, distribution, environment, kubeconfig, forbidden list, monitoring, dates). No bracket may survive:

```markdown
# [PROJECT_NAME] Chaos Constitution

## Core Principles

### I. Blast Radius Control (NON-NEGOTIABLE)
Never kill more than N-1 replicas of any quorum-based component (etcd, apiservers) where N is the current healthy replica count. `kill`/`instance_count` MUST be 1 unless the user explicitly justifies a higher value in the plan. Chaos targets exactly one namespace/component per test.

### II. Serial Execution Only (NON-NEGOTIABLE)
Exactly one test runs at a time. No new test starts until the previous test's recovery is verified.

### III. Recovery Verification (NON-NEGOTIABLE)
The experiment's steady-state checks MUST pass BEFORE each test and MUST pass again AFTER each test before proceeding. A test whose steady state does not recover within its declared recovery window is a FAIL.

### IV. Human Approval Gate (NON-NEGOTIABLE)
Every destructive command is shown to the user with a plain-English blast-radius description and requires an explicit yes in-session before execution. No batch/auto-continue.

### V. Observability
Capture `oc get events`, target pod/deployment state, and timestamps before and after each test (recorded in results.md).

## Environment Constraints
- Distribution: [openshift|kubernetes]
- Environment: [staging|production]
- Kubeconfig: [path]
- Forbidden namespaces/actions: [list]
- Monitoring: [none|cerberus|prometheus details]

## Governance
Amendments require user approval in-session and bump the version below. All plan/test generation MUST re-check this file (Constitution Check gate) and ERROR on violations rather than silently proceeding.

**Version**: 1.0 | **Ratified**: [DATE] | **Last Amended**: [DATE]
```

4. **Amend** (`{{ amend }}` provided): load the existing constitution, modify ONLY the named principle/section, bump `Last Amended` to today and the minor version (e.g. 1.0 -> 1.1), and leave everything else untouched. Show exactly what changed and get explicit approval before saving.

## Completion Report

Report: the constitution path, its version and dates, the environment constraints now in force, and which later stages re-check it (chaos-plan's Constitution Check gate and chaos-execute's approval/serial-execution gates).

## Done When

- [ ] `.chaos/constitution.md` exists
- [ ] Principles I-IV present, each still marked NON-NEGOTIABLE, wording verbatim
- [ ] Environment Constraints filled with real values (no `[brackets]` left)
- [ ] Version footer valid (version, ratified date, last-amended date)

## Next Step

Hand off to **chaos-specify** to turn a problem statement into the first experiment spec - or back to the stage that invoked the constitution (e.g. chaos-breakdown) now that the gate file exists.
