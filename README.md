# chaos-spec-kit

A spec-kit-style collection of prompt-only agent skills that take a natural-language problem statement about any OpenShift component's resilience and walk it through a staged, gated workflow: **problem statement → clarify → failure hypotheses → chaos constitution → krkn scenario plan → executable tests → one-by-one execution with verification and result recording**.

Modeled on GitHub's [spec-kit](https://github.com/github/spec-kit) (markdown prompt commands producing staged artifacts, a constitution gate, checklist tracking) and [krkn-chaos/krkn-skills](https://github.com/krkn-chaos/krkn-skills) `krkn-scenario` (`SKILL.md` frontmatter conventions, krknctl-metadata-grounded command generation, ask-before-generate gate). The execution engine is **krknctl** (preferred) with **krkn-hub docker** fallback — no raw `run_kraken.py` workflow. Component resolution uses an embedded catalog (verified against krkn upstream `scenarios/openshift/`) plus live `oc` discovery.

New here? Walk through your first experiment in the **[User Guide](docs/user-guide.md)** — every stage, with real sample content from the worked example.

![chaos-spec-kit flow: constitution → specify → breakdown → plan → tests → execute](assets/chaos-flow.gif)

*Replay of the full flow on a sample vLLM + llm-d resilience experiment. Interactive version: [`index.html`](index.html).*

## Workflow

```mermaid
flowchart LR
    A["chaos-specify<br/>problem statement"] -->|spec.md| CL["chaos-clarify<br/>requirements Q&A"]
    CL -->|spec.md + Clarifications| B["chaos-breakdown<br/>failure hypotheses"]
    B -->|hypotheses.md| C["chaos-constitution<br/>safety rules"]
    C -->|.chaos/constitution.md| D["chaos-plan<br/>krkn scenario mapping"]
    D -->|plan.md| E["chaos-tests<br/>executable commands"]
    E -->|tests.md| F["chaos-execute<br/>one-by-one + verification"]
    F -->|results.md| G["Results &<br/>follow-up hypotheses"]
    C -. "gate: re-checked by plan & execute" .-> D
    C -. "gate" .-> F
    CL -. "re-invokeable any time before planning" .-> D
```

Every stage writes a reviewable markdown artifact into `experiments/NNN-slug/` in the *user's* repo; the constitution lives at `.chaos/constitution.md` (project-level, one per repo) and gates both planning and execution.

## Install

### Option 1: skills CLI (recommended)

Install with the open [`skills` CLI](https://github.com/vercel-labs/skills) (see the [skills.sh docs](https://www.skills.sh/docs)). It needs Node.js (for `npx`) and installs the seven chaos skills (`chaos-specify`, `chaos-clarify`, `chaos-breakdown`, `chaos-constitution`, `chaos-plan`, `chaos-tests`, `chaos-execute`) for your AI agent:

```bash
# from the root of the repo you want to run chaos experiments in
cd /path/to/your-repo

# install all 7 skills into this repo (project-level, committed with your code)
npx skills add ddjain/chaos-spec-kit --project --skill '*'

# target a specific agent (e.g. Claude Code)
npx skills add ddjain/chaos-spec-kit --project --skill '*' --agent claude-code

# or install globally for your user, available in every repo
npx skills add ddjain/chaos-spec-kit --global --skill '*'

# preview the skills without installing
npx skills add ddjain/chaos-spec-kit --list
```

`ddjain/chaos-spec-kit` is the GitHub `owner/repo` source. Project installs are recorded in `skills-lock.json`; commit it so teammates restore the same skills with `npx skills install`. Update later with `npx skills update`, remove with `npx skills remove`. Review the skills before installing: skills.sh does not vouch for third-party skills.

### Option 2: manual

```bash
git clone https://github.com/ddjain/chaos-spec-kit.git
# project-level (Claude Code)
mkdir -p .claude/skills && cp -r chaos-spec-kit/skills/* .claude/skills/
# or user-level, available in every project
mkdir -p ~/.claude/skills && cp -r chaos-spec-kit/skills/* ~/.claude/skills/
```

### Verify

Start your agent in a repo that targets an OpenShift/Kubernetes cluster and run `chaos-specify` with a problem statement (see Quickstart). You also need `oc` (or `kubectl`) and [`krknctl`](https://github.com/krkn-chaos/krknctl) (docker is the fallback) on your PATH.

## Quickstart

The seven commands in order, using the etcd example problem statement:

```text
chaos-specify    problem: "Verify the cluster tolerates loss of a single etcd member and recovers within 2 minutes."
chaos-clarify    (one-question-at-a-time requirements Q&A; answers recorded into spec.md Clarifications)
chaos-breakdown  (decomposes spec.md into prioritized failure hypotheses)
chaos-constitution  (ratifies .chaos/constitution.md — required before planning)
chaos-plan       (maps hypotheses to krkn scenarios; constitution check gate)
chaos-tests      (compiles plan.md into the executable checklist)
chaos-execute    (runs tests one by one, approval gate per destructive command)
```

A complete worked example lives in [`examples/001-etcd-resilience/`](examples/001-etcd-resilience/) — see `spec.md`, `hypotheses.md`, `plan.md`, `tests.md` for the target shape of each artifact (no `results.md`; execution is environment-specific).

## Artifact layout

| Artifact | Written by | Purpose |
|---|---|---|
| `experiments/NNN-slug/spec.md` | chaos-specify | problem statement, steady state (with verify commands), success criteria, reporting expectations (run/summary/bug reports, evidence) |
| `experiments/NNN-slug/spec.md` `## Clarifications` (appended by chaos-clarify) | chaos-clarify | session-dated Q&A; every answer durably recorded in the spec |
| `experiments/NNN-slug/hypotheses.md` | chaos-breakdown | prioritized IF-ON-THEN failure hypotheses with blast-radius math |
| `.chaos/constitution.md` | chaos-constitution | project-level NON-NEGOTIABLE safety rules (one per repo) |
| `experiments/NNN-slug/plan.md` | chaos-plan | constitution check + krkn scenario mapping with grounded parameters |
| `experiments/NNN-slug/tests.md` | chaos-tests | thin checklist index (`- [ ]` tracked) linking each test to its folder |
| `experiments/NNN-slug/tests/TNNN-slug/spec.md` | chaos-tests | per-test spec: what it is/does, blast radius, prerequisites, steps to reproduce, Pre/Run/Post, expected result |
| `experiments/NNN-slug/tests/TNNN-slug/runs/run-NNN/report.md` + `artifacts/` | chaos-execute | per-run report linking to captured artifacts (source of truth) |
| `experiments/NNN-slug/tests/TNNN-slug/summary.md` | chaos-execute | scenario summary rolling up all runs of the test |
| `experiments/NNN-slug/tests/TNNN-slug/bugs/BUG-NNN.md` | chaos-execute | bug report per failure / non-recovery |
| `experiments/NNN-slug/results.md` | chaos-execute | per-run outcomes linking to reports + summary table |
| `.chaos/experiment.json` | chaos-specify | active-experiment pointer: `{"directory": "experiments/NNN-slug", "created": "YYYY-MM-DD"}` |

Experiment directories are numbered sequentially (`NNN` = max existing + 1). Stages after specify resolve the active experiment from `.chaos/experiment.json`, or accept an `experiment` argument override; if neither exists they stop and point back to chaos-specify.

## Safety model

- **I. Blast Radius Control (NON-NEGOTIABLE)** — never more than N-1 replicas of a quorum-based component; `kill`/`instance_count` = 1 unless explicitly justified; one namespace/component per test.
- **II. Serial Execution Only (NON-NEGOTIABLE)** — exactly one test at a time; no new test until the previous one's recovery is verified.
- **III. Recovery Verification (NON-NEGOTIABLE)** — steady-state checks pass BEFORE and AFTER each test; no recovery within the declared window = FAIL.
- **IV. Human Approval Gate (NON-NEGOTIABLE)** — every destructive command is shown with a plain-English blast-radius description and requires an explicit in-session yes; no batch/auto-continue.
- Constitution violations ERROR at chaos-plan's Constitution Check gate and are refused at execution — they are moved to Rejected Hypotheses, never silently planned.

## Prerequisites

- `oc` (or `kubectl`) on PATH — cluster access is needed only from chaos-plan's live target discovery and chaos-execute; specifying, breakdown, and test generation work offline
- `krknctl` for execution, or `docker` as fallback (krkn-hub images from `quay.io/krkn-chaos/krkn-hub:<scenario-tag>`)
- No cluster, krknctl, or docker required for stages 1–4 (specify, breakdown, constitution, plan-catalog mode)

## Skills

| Skill | Entry | Arguments |
|---|---|---|
| `chaos-specify` | workflow entry point | `problem` (required) |
| `chaos-clarify` | after specify; re-invokeable before plan | `topic` (optional) |
| `chaos-breakdown` | after clarify | `focus` (optional) |
| `chaos-constitution` | before plan (if missing) | `amend` (optional) |
| `chaos-plan` | after breakdown + constitution | `experiment` (optional) |
| `chaos-tests` | after plan | `experiment` (optional) |
| `chaos-execute` | after tests | `experiment`, `test` (optional) |
