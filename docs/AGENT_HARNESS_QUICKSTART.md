# Agent Harness Quickstart — OpenShift AI Ops Self-Healing Platform

This file is orientation only. Procedure lives in the skills and guides it points at.

---

## Read Order

| Step | File | Why |
|------|------|-----|
| 1 | **This file** | Orient: what to read, in what order |
| 2 | **`AGENTS.md`** (repo root) | What the project is; entry points; approval gates; maintainer rules; skill index; known drift |
| 3 | **Relevant skill** (see below) | Procedure for a specific task |
| 4 | **`docs/explanation/ai-agent-development-guide.md`** | Full development guide (1,819 lines); also at `docs/explanation/AGENTS.md` — same file |
| 5 | **`CLAUDE.md`** | Deployment workflow quick reference; troubleshooting (1,696 lines) |

Read `AGENTS.md` §Known Drift before trusting the deep guides. Several widely-cited commands and paths are stale.

---

## Skills

Three project skills are installed under `.claude/skills/`:

| Skill name | Path | Use when |
|-----------|------|----------|
| `adr-lifecycle` | `.claude/skills/adr-lifecycle/SKILL.md` | Creating or updating an ADR, maintaining `docs/adrs/README.md` index, running ADR status audit or cluster-side validation |
| `platform-deploy-validate` | `.claude/skills/platform-deploy-validate/SKILL.md` | Deploying the platform (18-step workflow), running ArgoCD health checks, triggering Tekton validation or model training |
| `github-issue-resolver` | `.claude/skills/github-issue-resolver/SKILL.md` | GitHub Actions CI failures, failed PRs, Dependabot issues via `gh` CLI |

> Names and descriptions match each skill's SKILL.md frontmatter verbatim.

---

## Read-Only Entry Points

Confirmed in the Stage 1 inventory (commit `6d35c0e7`). These make no cluster or infrastructure changes:

| Command | Defined at | Purpose |
|---------|------------|---------|
| `git submodule update --init` | `.gitmodules` | Initialize `common/` submodule — required before any `make operator-deploy` invocation |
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
| Deployment workflow (18 steps) with approval stops | `.claude/skills/platform-deploy-validate/SKILL.md` |
| ADR authoring, indexing, and validation | `.claude/skills/adr-lifecycle/SKILL.md` |
| CI/CD failure handling | `.claude/skills/github-issue-resolver/SKILL.md` |
| Approval gates for all cluster paths | `AGENTS.md` §Approval-Gated Paths |
| Maintainer rules (DCO, branch names, commit format) | `AGENTS.md` §Maintainer Rules |
| Known stale guidance and authoritative sources | `AGENTS.md` §Known Drift |
| Architectural decisions (65 ADRs) | `docs/adrs/README.md` |
| ADR implementation status | `docs/adrs/IMPLEMENTATION-TRACKER.md` |
| Ansible roles and playbooks | `ansible/roles/`, `ansible/playbooks/` |
| Tekton pipelines | `tekton/pipelines/`, `tekton/tasks/` |
