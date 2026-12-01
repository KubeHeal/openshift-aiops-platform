# Agent Harness Quickstart — OpenShift AI Ops Self-Healing Platform

This file is orientation only. Procedure lives in the skills and guides it points at.

---

## Read Order

| Step | File | Why |
|------|------|-----|
| 1 | **This file** | Orient: what to read, where to start |
| 2 | **`AGENTS.md`** (root) | What the project is, entry points, approval gates, maintainer rules, known drift |
| 3 | **Relevant skill** (see below) | Procedure for a specific task |
| 4 | **`docs/explanation/ai-agent-development-guide.md`** | Full development guide (1,819 lines); also at `docs/explanation/AGENTS.md` — same file |
| 5 | **`CLAUDE.md`** | 18-step deployment workflow, topology guidance, troubleshooting (1,696 lines) |

Read `AGENTS.md` §Known Drift before trusting the deep guides. Several widely-cited commands and paths are stale.

---

## Skills

One project skill is installed:

| Skill name | Path | Covers |
|-----------|------|--------|
| `github-issue-resolver` | `.claude/skills/github-issue-resolver/SKILL.md` | GitHub Actions CI failures, failed PRs, Dependabot issues via `gh` CLI |

> Name and description verified against `.claude/skills/github-issue-resolver/SKILL.md` lines 2–3.

---

## Read-Only Entry Points

Confirmed in the Stage 1 inventory (commit `6d35c0e7`). These make no cluster or infrastructure changes:

| Command | Defined at | Purpose |
|---------|------------|---------|
| `git submodule update --init` | `.gitmodules` | Initialize `common/` submodule — required before any `make operator-deploy` or `make operator-deploy-prereqs` invocation |
| `make help` | `Makefile-common:7` | List all make targets |
| `make show-cluster-info` | `Makefile:16` | Print cluster topology, OCP version, platform |
| `make check-prerequisites` | `Makefile:22` | Dry-run cluster readiness (no changes) |
| `scripts/audit-adr-status.sh` | `scripts/audit-adr-status.sh` | ADR status audit (no cluster required) |
| `pre-commit run --all-files` | `.cursorrules:14` | Run security and lint checks |

For deployment, model training, cluster operations, and secret handling — see `AGENTS.md` §Approval-Gated Paths. Those require explicit human approval before execution.

---

## Where to Find Things

| What | Where |
|------|-------|
| Deployment workflow (18 steps) | `CLAUDE.md` §3 |
| Troubleshooting common issues | `CLAUDE.md` §5 |
| Architectural decisions (65 ADRs) | `docs/adrs/README.md` |
| ADR implementation status | `docs/adrs/IMPLEMENTATION-TRACKER.md` |
| Ansible roles and playbooks | `ansible/roles/`, `ansible/playbooks/` |
| Helm charts | `charts/hub/`, `charts/notebooks/` |
| Tekton pipelines | `tekton/pipelines/`, `tekton/tasks/` |
| ADR validation scripts | `validators/`, `scripts/validate-31-adrs.sh` |
| Maintainer rules | `AGENTS.md` §Maintainer Rules; `CONTRIBUTING.md`; `.cursorrules` |
| Known stale guidance | `AGENTS.md` §Known Drift |
