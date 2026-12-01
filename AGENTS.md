# AI Agent Development Guide

**This file has moved!**

Please see the updated location: [docs/explanation/ai-agent-development-guide.md](docs/explanation/ai-agent-development-guide.md)

This redirect will be maintained for compatibility, but all new links should reference the new location in the Diataxis documentation structure.

---

<!-- Stage 3 additions — orientation sections added 2026-12-01; existing redirect above preserved verbatim -->

## What This Project Is

The **OpenShift AI Ops Self-Healing Platform** is a production-ready AIOps solution that combines deterministic automation (Machine Config Operator, rule-based remediation) with ML-driven anomaly detection (Isolation Forest, LSTM via KServe) to self-heal OpenShift clusters. Deployment is GitOps-driven via the Validated Patterns Framework (ArgoCD + Helm). A Go-based coordination engine and a Go-based MCP server live in separate external repositories.

> Source: `docs/explanation/ai-agent-development-guide.md` lines 40–57; `CLAUDE.md` §1; external repos `KubeHeal/openshift-coordination-engine` and `KubeHeal/openshift-cluster-health-mcp`

---

## Read Order

| Step | File | What it covers |
|------|------|----------------|
| 1 | **`AGENTS.md`** (this file) | Orientation: what, where, what requires approval, known drift |
| 2 | **`docs/explanation/ai-agent-development-guide.md`** | Full development guide (1,819 lines); also at `docs/explanation/AGENTS.md` — same file |
| 3 | **`CLAUDE.md`** | 18-step deployment workflow, topology guidance, troubleshooting (1,696 lines) |
| 4 | **Relevant skill** | Procedure for a specific task — see [Skill Index](#skill-index) |
| 5 | **`docs/adrs/README.md`** | 65 Architectural Decision Records; architectural decisions are binding |

> `docs/explanation/AGENTS.md` and `docs/explanation/ai-agent-development-guide.md` are the same 1,819-line file. Treat them as one source. Read `AGENTS.md` §Known Drift before trusting either.

---

## Read-Only Entry Points

These commands are confirmed in the Stage 1 inventory and make no cluster or infrastructure changes:

| Command | Defined at | Purpose |
|---------|------------|---------|
| `git submodule update --init` | `.gitmodules` | Initialize `common/` submodule — **required before any deployment step** |
| `make help` | `Makefile-common:7` | List all available make targets |
| `make show-cluster-info` | `Makefile:16` | Print cluster topology, OCP version, platform |
| `make check-prerequisites` | `Makefile:22` | Dry-run cluster readiness (no changes made) |
| `scripts/audit-adr-status.sh` | `scripts/audit-adr-status.sh` | ADR status audit (no cluster required) |
| `pre-commit run --all-files` | `.cursorrules:14` | Run security and lint hooks locally |

---

## Skill Index

Four project skills are installed under `.claude/skills/`:

| Path | Name | Description |
|------|------|-------------|
| `.claude/skills/adr-lifecycle/SKILL.md` | `adr-lifecycle` | Create, update, deprecate, and validate Architectural Decision Records for the OpenShift AI Ops Self-Healing Platform. Covers authoring new ADRs, maintaining the index and implementation tracker, running the status audit, and running cluster-side ADR validation scripts. |
| `.claude/skills/platform-deploy-validate/SKILL.md` | `platform-deploy-validate` | Deploy and validate the OpenShift AI Ops Self-Healing Platform on a live cluster. Covers the 18-step deployment workflow (ROSA HA, SNO, and HA topologies), prerequisite setup including submodule initialization, ArgoCD health checks, Tekton validation pipelines, and post-deployment model training. |
| `.claude/skills/kubeheal-ecosystem/SKILL.md` | `kubeheal-ecosystem` | Understand and operate the KubeHeal GitHub organization as an integrated system. Covers the repo map, three recurring cross-repo tasks (API contract maintenance, OCP version window sync, chart sync to operator release), and the runtime coupling between the platform, coordination engine, MCP server, and kubeheal-operator. |
| `.claude/skills/github-issue-resolver/SKILL.md` | `github-issue-resolver` | Strategically resolves GitHub Actions failures, failed pull requests, and Dependabot issues using the gh CLI. Use when managing CI/CD failures, PR check failures, merge conflicts, or automated dependency updates. Triggers on mentions of failed workflows, broken builds, failing tests, Dependabot PRs, or GitHub Actions issues. |

> Names and descriptions copied verbatim from each skill's SKILL.md frontmatter (`name:` and `description:` fields).

---

## Approval-Gated Paths

The following operations create, modify, or destroy cluster resources, cloud infrastructure, secrets, or remote state. Each requires explicit human approval before execution. No agent should run these automatically.

| Operation | Command / Entry Point | What it touches |
|-----------|----------------------|-----------------|
| Cluster provisioning | `scripts/create-rosa-cluster.sh`; `make create-rosa-cluster` (`Makefile:8`) | Creates ROSA cluster, GPU machine pool, S3 bucket on AWS |
| Cluster infrastructure | `scripts/configure-cluster-infrastructure.sh`; `make configure-cluster` (`Makefile:12`) | Installs ODF/NooBaa, scales MachineSets |
| Prerequisites deploy | `ansible-navigator run ansible/playbooks/operator_deploy_prereqs.yml` | Creates namespaces, RBAC, secrets on cluster |
| Pattern deploy | `make operator-deploy` (`Makefile-common:17`) | Deploys VP Operator, creates ArgoCD Application, syncs platform |
| Full install with secrets | `make install` (`Makefile-common:21`); `deploy.sh` | Pattern deploy + loads secrets to cluster |
| Secret loading | `make load-secrets` (`Makefile-common:32`) | Writes secrets to cluster |
| Pattern uninstall | `make uninstall` (`Makefile-common:24`) | Removes pattern from cluster (experimental) |
| Model training | `scripts/trigger-model-training.sh`; `tkn pipeline start …` | Starts Tekton training pipelines on cluster |
| Cluster upgrade | `scripts/upgrade-cluster.sh` | OCP / RHOAI version upgrade |
| Secret removal from git | `scripts/remove-secrets-from-git-history.sh` | Rewrites git history |
| Emergency cleanup | `scripts/emergency-security-cleanup.sh` | Destructive cluster cleanup |
| Push / PR | `git push`; `gh pr create` | Publishes changes; triggers CI and notifies maintainers |

> The `platform-deploy-validate` skill (`.claude/skills/platform-deploy-validate/SKILL.md`) carries explicit `⛔ APPROVAL STOP` markers for every cluster-modifying operation listed above. The `kubeheal-ecosystem` skill (`.claude/skills/kubeheal-ecosystem/SKILL.md`) carries approval stops for cross-repo pushes (chart sync, operator release, CE/MCP API changes). The `adr-lifecycle` skill (`.claude/skills/adr-lifecycle/SKILL.md`) marks cluster-side ADR validation commands similarly. The `github-issue-resolver` skill (`.claude/skills/github-issue-resolver/SKILL.md`) carries its own approval stops for PR merges and workflow re-runs. Follow whichever skill governs the path you are taking.

---

## Maintainer Rules

Verified in the repository. Follow these on every contribution:

| Rule | Source |
|------|--------|
| All commits must carry a DCO sign-off: `git commit -s` | `CONTRIBUTING.md` lines 19–24 |
| Branch names follow `feat/`, `fix/`, `docs/`, `chore/`, `hotfix/`, `release/` prefixes | `CONTRIBUTING.md` lines 81–89 |
| Run `pre-commit run --all-files` before every push | `.cursorrules` lines 14–19 |
| Architectural changes require a new ADR in `docs/adrs/`; update `docs/adrs/README.md` index | `CONTRIBUTING.md` lines 113–118 |
| Never commit `values-global.yaml` or `values-secret.yaml`; commit only `*.yaml.example` / `*.yaml.template` variants | `CONTRIBUTING.md` lines 122–124 |
| Update `CHANGELOG.md` on every PR | `.github/pull_request_template.md` checklist |
| Never commit `my-pattern/` to git; it is a reference-only directory and must remain in `.gitignore` | `docs/explanation/AGENTS.md` lines 14, 152–156 |
| Commit message format: `<type>(<scope>): <description>` (types: feat, fix, docs, chore, refactor, test) | `.cursorrules` lines 193–212 |

---

## Nested Agent Files

This repository carries multiple agent-instruction files. Each is scoped independently; this root file is orientation only:

| File | Scope | Lines |
|------|-------|-------|
| `docs/explanation/AGENTS.md` (= `docs/explanation/ai-agent-development-guide.md`) | Full platform development guide | 1,819 |
| `CLAUDE.md` | Claude Code quick reference: 18-step deployment, troubleshooting, response patterns | 1,696 |
| `.cursorrules` | Git/security workflow, code style, commit conventions | 212 |
| `reference/ansible-execution-environment/AGENTS.md` | Ansible Execution Environment build/test workflow | 151 |

> `CLAUDE.md` and `docs/explanation/AGENTS.md` carry overlapping guidance and have one confirmed conflict (coordination engine language). See §Known Drift below.

---

## Known Drift

Stage 1 inspection (2026-12-01, commit `6d35c0e7`) found these stale or broken items. Each is a caution for the next agent, not a silent correction. The authoritative source is named.

1. **`make operator-deploy-prereqs` is unreachable** — cited 4× in `CLAUDE.md` and throughout `docs/explanation/AGENTS.md` as mandatory "Step 11". The target is absent from `Makefile` and `Makefile-common`. It lives in the `common/` git submodule (`validatedpatterns/common.git`), which is registered in `.gitmodules` but uninitialized in this checkout (`git submodule status` returns `-f365ecd1b73befb8971192d35c4745463e948e37 common`; `common/` is empty). **No documentation currently instructs anyone to run `git submodule update --init`.** Until the submodule is initialized, all `make operator-deploy-prereqs` and `make -f common/Makefile …` invocations will fail silently or error.

2. **`src/coordination-engine/` does not exist** — `docs/explanation/AGENTS.md` lines 733, 742, 934, 1628 document it as a local Python Flask development path. The coordination engine was migrated to Go and moved to external repo `KubeHeal/openshift-coordination-engine` per ADR-038 (`docs/adrs/038-go-coordination-engine-migration.md`, accepted 2026-01-07). Authoritative source: ADR-038.

3. **`PRD.md` does not exist** — cited as the project vision source at `docs/explanation/AGENTS.md` lines 49, 647, 688, 703. The file is absent from this checkout. Authoritative source: filesystem.

4. **Coordination engine language conflict** — `docs/explanation/AGENTS.md` line 141 says "Coordination Engine (Python)"; `CLAUDE.md` says "Go-based". ADR-038 (`docs/adrs/038-go-coordination-engine-migration.md`) confirms Go. The Python description in `docs/explanation/AGENTS.md` is stale.

5. **ADR count mismatch** — `docs/explanation/AGENTS.md` line 147 says "29+ Architectural Decision Records"; `docs/adrs/IMPLEMENTATION-TRACKER.md` says 54; actual file count in `docs/adrs/`: 65. Authoritative source: filesystem.

6. **`python scripts/validate_notebooks.py`** — referenced in `docs/explanation/AGENTS.md` line 625 as a notebook validation command. No such file exists in `scripts/`. The actual entry point is `tests/notebook_tests.py` (cited in `.github/workflows/ci.yml` line 49).

7. **`results/` directory** — referenced in `docs/adrs/ADR-VALIDATION-SYSTEM.md` as the ADR validation output directory. The directory does not exist in this checkout; ADR validation scripts cannot write reports without it.

8. **`make -f common/Makefile …` commands** — cited throughout `docs/explanation/AGENTS.md` as the deployment invocation form. The `common/` submodule is uninitialized (empty directory); these commands are unavailable until `git submodule update --init` is run. `make argo-healthcheck` and other targets in `Makefile-common` are reachable without `common/` because `Makefile-common` is a separate tracked file.
