---
name: kubeheal-ecosystem
description: Understand and operate the KubeHeal GitHub organization as an integrated system. Covers the repo map, three recurring cross-repo tasks (API contract maintenance, OCP version window sync, chart sync to operator release), and the runtime coupling between the platform, coordination engine, MCP server, and kubeheal-operator.
metadata:
  scope: cross-repo — KubeHeal/openshift-aiops-platform, KubeHeal/openshift-coordination-engine, KubeHeal/openshift-cluster-health-mcp, KubeHeal/kubeheal-operator
  triggers:
    - Any change to the CE REST API surface
    - Adding or dropping an OCP version from the support window
    - Any change to charts/hub/ that should ship via OLM/OperatorHub
    - KServe InferenceService rename in the main platform
---

# KubeHeal Ecosystem Skill

Covers how the four active KubeHeal repositories form a single platform, what each owns, where the coupling boundaries are, and the three recurring tasks that require cross-repo coordination.

> **Existing guidance**: `docs/explanation/ai-agent-development-guide.md` (1,819 lines) mentions the external repos but documents them from the outside. This skill covers the cross-repo operational detail those guides omit. It does not replace the per-repo CLAUDE.md files (`openshift-coordination-engine/CLAUDE.md` at 223 lines; `openshift-cluster-health-mcp/CLAUDE.md` at 370 lines) — those are the authoritative references for work inside each repo.

---

## Quick Diagnostics

Run these before any cross-repo work. If a check fails, **stop and reconcile** — do not proceed on stale state.

```bash
# 1. Confirm CE version matches what the main platform deploys
# In openshift-coordination-engine:
grep -E "^version:|^appVersion:" charts/coordination-engine/Chart.yaml
# Expected as of CE HEAD 21eb0b20: version: 1.2.0 / appVersion: "1.2.0"

# 2. Confirm MCP server's CE URL default matches the CE Kubernetes service name
# In openshift-cluster-health-mcp:
grep "COORDINATION_ENGINE_URL" internal/server/config.go
# Expected (line 70): getEnv("COORDINATION_ENGINE_URL", "http://coordination-engine:8080")
# Service name "coordination-engine" must match what charts/hub/ deploys in self-healing-platform namespace

# 3. Confirm kubeheal-operator chart version
grep "^VERSION " Makefile   # In kubeheal-operator repo
# Expected as of HEAD 3e80c7fd: VERSION ?= 0.1.10

# 4. Confirm the OCP version window is consistent across all repos
# Check openshift-coordination-engine:
ls charts/coordination-engine/values-ocp-*.yaml   # Should show 4.19, 4.20, 4.21, 4.22
# Check openshift-cluster-health-mcp:
ls charts/openshift-cluster-health-mcp/values-ocp-*.yaml  # Should match
# Check openshift-aiops-platform:
grep "OpenShift.*4\." CLAUDE.md | head -3   # Should show same range

# 5. Confirm API-CONTRACT.md is up to date (CE repo)
head -10 API-CONTRACT.md   # Should cite MCP server commit 90564fa6 or newer
```

If check 2 or 5 shows a mismatch, the API contract has drifted. See [Task 1 — API Contract Maintenance](#task-1--api-contract-maintenance).

---

## Repo Map

Four active repositories; `self-healing-workshop` is excluded (Antora docs, no toolchain coupling).

```
openshift-aiops-platform  (HUB — GitOps source of truth)
│   charts/hub/           ──sync──▶  kubeheal-operator/helm-charts/self-healing-platform/
│   Makefile:28           ──────────  make sync-operator-chart
│   k8s/   (deploys CE, MCP, ESO, KServe InferenceServices)
│
├──▶  openshift-coordination-engine  (ORCHESTRATION LAYER)
│         API: http://coordination-engine:8080/api/v1
│         Calls:  KServe InferenceServices in self-healing-platform namespace
│         Calls:  Prometheus, ArgoCD, MCO (via integrations/)
│         Called by: MCP server (upstream), ML notebooks (via /api/v1/anomalies)
│         API-CONTRACT.md ◀──────── living contract vs MCP server
│
├──▶  openshift-cluster-health-mcp  (INTERFACE LAYER)
│         Calls:  coordination-engine:8080  (COORDINATION_ENGINE_URL env)
│         Calls:  KServe InferenceServices  (KSERVE_NAMESPACE=self-healing-platform)
│         Exposes: MCP protocol to OpenShift Lightspeed
│
└──▶  kubeheal-operator  (DISTRIBUTION LAYER — OLM packaging)
          helm-charts/ ◀──── one-way sync from charts/hub/
          Releases via OLM/OperatorHub; no logic, only packaging
```

**Data / control flow**:
Prometheus → ML notebooks → `POST /api/v1/anomalies` (CE) → CE orchestrates remediation → MCO / ArgoCD / KServe
OpenShift Lightspeed → MCP server → CE REST API

---

## Task 1 — API Contract Maintenance

**When**: Any change to the CE REST API surface (request shape, response fields, new endpoint, field rename).
**Repos involved**: `openshift-coordination-engine` and `openshift-cluster-health-mcp`.
**Living document**: `API-CONTRACT.md` in `openshift-coordination-engine` (HEAD `21eb0b20`).

### What the contract tracks

`API-CONTRACT.md` documents the CE's current response shapes for each endpoint and explicitly lists mismatches against a **pinned MCP server commit** (`90564fa6`). As of that pin, mismatches exist for: anomaly JSON field names, create-incident response shape, predict `trend` field, `GET /api/v1/capacity/trends`, and `GET /api/v1/cluster/status`.

### Steps when the CE API changes

> ⛔ **APPROVAL STOP** — pushing to either repo publishes changes. Obtain human approval before `git push` or opening a PR.

1. **In `openshift-coordination-engine`**: update the endpoint implementation, then update `API-CONTRACT.md` to reflect the new response shape and re-pin the target MCP server commit that the new shape was verified against.

2. **In `openshift-cluster-health-mcp`**: update `pkg/clients/coordination_engine.go` to match the new field names or response shape. The file `internal/server/config.go` line 70 sets the CE URL; do not change the default unless the Kubernetes service name changes.

3. **Verify locally** (CE repo):
   ```bash
   make test          # unit tests
   make test-integration  # integration tests (needs cluster or mock)
   ```

4. **Verify locally** (MCP repo):
   ```bash
   make test
   make test-coverage
   ```

5. **Open PRs in both repos** in the same GitHub milestone so reviewers can see the paired change.

### Key API endpoints (from `API-CONTRACT.md` and `docs/API.md` in CE repo)

Base URL: `http://coordination-engine:8080/api/v1`

| Endpoint | Caller | Notes |
|----------|--------|-------|
| `GET /health` | MCP server, Kubernetes liveness probe | Lightweight; does not check dependencies |
| `POST /api/v1/anomalies` | ML notebooks, MCP server | Primary input for anomaly events |
| `POST /api/v1/incidents` | MCP server | Create incident from anomaly |
| `GET /api/v1/incidents` | MCP server | List active incidents |
| `POST /api/v1/remediation/trigger` | MCP server | Trigger a remediation action |
| `GET /api/v1/capacity/trends` | MCP server | Capacity / predictive analytics — **MISMATCH in current contract** |
| `GET /api/v1/cluster/status` | MCP server | Cluster status summary — **MISMATCH in current contract** |

---

## Task 2 — OCP Version Window Management

**When**: Adding a new OCP minor version to the support window, or dropping an old one.
**Repos involved**: All three active technical repos.
**Current window**: 4.20, 4.21, 4.22 (CE also has a legacy 4.19 file).

### What must move together

| Repo | File(s) to change | Action |
|------|-------------------|--------|
| `openshift-coordination-engine` | `charts/coordination-engine/values-ocp-<NEW>.yaml` | Copy nearest existing file; update image tags and any version-specific overrides |
| `openshift-cluster-health-mcp` | `charts/openshift-cluster-health-mcp/values-ocp-<NEW>.yaml` | Same pattern |
| `openshift-aiops-platform` | `CLAUDE.md` §10 version table; `values-hub.yaml.example` line 12; `scripts/detect-ocp-version.sh` | Update documented range and detection script |
| `openshift-aiops-platform` | Possibly a new ADR if the upgrade involves breaking changes | Per `CONTRIBUTING.md` lines 113–118 |

Detect the current OCP version in this repo:

```bash
bash .claude/skills/kubeheal-ecosystem/scripts/detect-ocp-version.sh
# scripts/detect-ocp-version.sh — requires oc login
```

### Steps

> ⛔ **APPROVAL STOP** — pushing to any repo and opening PRs requires human approval.

1. Create the new per-version values file in each repo (copy nearest version, adjust).
2. Update `openshift-aiops-platform` CLAUDE.md and `values-hub.yaml.example`.
3. Update `scripts/detect-ocp-version.sh` if it has a hardcoded version list.
4. Open coordinated PRs (one per repo); link them in each PR description.
5. After all three merge, run a full E2E on the new OCP version: `.github/workflows/validate-pattern.yml` in the main platform repo (workflow_dispatch, requires `OCP_API_URL` and `OCP_TOKEN` secrets — cannot run locally).

---

## Task 3 — Chart Sync → Operator Release

**When**: Any change to `charts/hub/` in `openshift-aiops-platform` that should ship via OLM/OperatorHub.
**Repos involved**: `openshift-aiops-platform` (source) → `kubeheal-operator` (target).
**Script**: `scripts/sync-operator-chart.sh` (`Makefile:28` in main platform repo).

### What the sync does

`scripts/sync-operator-chart.sh` (documented in its header lines 1–13):
- Clones `KubeHeal/kubeheal-operator` into a temp directory
- Replaces `helm-charts/self-healing-platform/` with the contents of `charts/hub/`
- **Excludes** VP-specific ArgoCD templates: `argocd-application.yaml`, `argocd-application-hub.yaml` (these are Validated Patterns-only; the operator uses a different deployment model)
- Commits the result with a message citing the upstream commit hash
- Optionally pushes (requires `--push` flag)

### Full release procedure

> ⛔ **APPROVAL STOP** — the `--push` flag writes to `KubeHeal/kubeheal-operator`; tagging triggers CI release to Quay. Obtain human approval before each step.

**Step 1: Run the sync (dry-run first)**

```bash
# From openshift-aiops-platform root
bash .claude/skills/kubeheal-ecosystem/scripts/sync-operator-chart.sh --dry-run
# Review what would change, then:
bash .claude/skills/kubeheal-ecosystem/scripts/sync-operator-chart.sh --push
# or: make sync-operator-chart SYNC_ARGS="--push"  (Makefile:28)
```

**Step 2: In `kubeheal-operator` repo — bump VERSION and regenerate bundle**

```bash
# Edit Makefile line 1: VERSION ?= 0.1.X  → increment patch (or minor for breaking changes)
# Then regenerate OLM bundle manifests:
make bundle
# This calls: operator-sdk generate kustomize manifests, then kustomize build config/manifests | operator-sdk generate bundle
```

**Step 3: Commit and tag**

```bash
git add -A
git commit -s -m "chore: sync chart from openshift-aiops-platform@<COMMIT_SHA>"
git tag v<NEW_VERSION>
git push origin main --tags
# Pushing a v* tag triggers .github/workflows/ci.yml release job → image build → Quay push
```

**Step 4: Verify**

- CI on `kubeheal-operator` passes (`ci.yml`: lint → build → bundle-validate → release)
- Image appears at `quay.io/takinosh/kubeheal-operator:v<NEW_VERSION>`

### What is NOT in the bundle

The VP framework ArgoCD templates (`argocd-application.yaml`, `argocd-application-hub.yaml`) are excluded by the sync script. The operator uses OLM instead of Validated Patterns ArgoCD deployment.

---

## Task 4 — KServe InferenceService Name Coupling

This is not a standalone recurring task but a constraint that affects both Task 1 and any rename of KServe InferenceServices in the main platform.

**Where names are hardcoded**:
- CE `CLAUDE.md` line 49: `KSERVE_ANOMALY_DETECTOR_SERVICE=anomaly-detector-predictor` (default env var)
- CE `internal/integrations/kserve_client.go`: calls KServe InferenceServices in the `self-healing-platform` namespace
- MCP server `internal/server/config.go` line 72: `KSERVE_NAMESPACE: getEnv("KSERVE_NAMESPACE", "self-healing-platform")`
- Main platform `tekton/pipelines/model-serving-validation-pipeline.yaml`: references InferenceService names

**Rule**: If the main platform renames an InferenceService (e.g. from `anomaly-detector` to something else), the CE env var default and any MCP server KServe client code must update in the same release.

---

## Common Failure Modes

| Symptom | Cause | Correct Response |
|---------|-------|-----------------|
| MCP server returns 502/503 on anomaly calls | `ENABLE_COORDINATION_ENGINE=false` (the default; `config.go` line 76) or CE pod not running | Check `oc get pods -n self-healing-platform -l app=coordination-engine`; set `ENABLE_COORDINATION_ENGINE=true` in MCP Helm values |
| CE receives anomaly data but KServe prediction returns empty | `ENABLE_KSERVE=false` (default) or InferenceService not ready | Set `ENABLE_KSERVE=true`; check `oc get inferenceservices -n self-healing-platform` |
| `API-CONTRACT.md` cites a stale MCP commit | Contract was not updated after MCP server PR merged | Update CE's `API-CONTRACT.md` to cite new MCP HEAD; list any new mismatches |
| kubeheal-operator chart diverges from main platform | Chart was updated in main platform without running sync | Run `sync-operator-chart.sh --dry-run` to see the diff; commit `5ec6045` in kubeheal-operator shows the expected commit-citation format |
| `make bundle` fails in kubeheal-operator | `operator-sdk` or `kustomize` not installed or wrong version | CI pins `operator-sdk v1.42.3` (`.github/workflows/ci.yml`); install that version locally |
| OCP version values file missing for a new cluster | New OCP minor deployed but values file not created in CE or MCP repo | Follow Task 2 steps; copy nearest version file |
| CE Helm chart version and VERSION in `Makefile` diverge | Bundle regenerated without updating `charts/coordination-engine/Chart.yaml` | They must match: `VERSION ?= X.Y.Z` in Makefile and `version: X.Y.Z` in `Chart.yaml` |
| Sync script excludes a template that the operator needs | VP-specific exclusion list in `sync-operator-chart.sh` is too broad | Review `EXCLUDE_FILES` array in `scripts/sync-operator-chart.sh`; add or remove entries deliberately |

---

## Known Drift

| Stale claim | Location | Authoritative source |
|-------------|----------|---------------------|
| "Coordination Engine (Python)" | `docs/explanation/AGENTS.md` line 141 | CE is Go, migrated per ADR-038 (`docs/adrs/038-go-coordination-engine-migration.md`); CE repo HEAD `21eb0b20` |
| `src/coordination-engine/` as a local path | `docs/explanation/AGENTS.md` lines 733, 742, 934 | Directory absent; CE lives at `KubeHeal/openshift-coordination-engine` |
| MCP server described as TypeScript/Node.js | ADR-014 (`docs/adrs/014-openshift-aiops-platform-mcp-server.md`, superseded) | MCP server is Go per ADR-036; MCP repo HEAD `90564fa6` |
| API mismatch fields: anomaly JSON names, create-incident response, predict `trend`, capacity trends, cluster status | `API-CONTRACT.md` in `openshift-coordination-engine` (against MCP commit `90564fa6`) | These fields are **not yet aligned**; do not assume they work end-to-end without verification |
| `self-healing-workshop` as an operational repo | — | Workshop is Antora docs only; no toolchain coupling; excluded from this skill's scope |
| `ENABLE_COORDINATION_ENGINE` defaults to `false` | `openshift-cluster-health-mcp/internal/server/config.go` line 76 | The integration is opt-in by default; it must be explicitly enabled in MCP Helm values to activate CE calls |

---

## Version & Dependency Sync

The following surfaces must stay consistent across repos when any one changes.

| Surface | openshift-coordination-engine | openshift-cluster-health-mcp | openshift-aiops-platform | kubeheal-operator |
|---------|-------------------------------|------------------------------|--------------------------|-------------------|
| Go version | `go.mod`: go 1.27.0, toolchain 1.27.3 | `go.mod`: go 1.25.0 | N/A (Ansible/Python) | N/A (Helm operator) |
| k8s.io client | `v0.33.0` | `v0.33.7` | N/A | N/A |
| OCP support window | 4.19, 4.20, 4.21, 4.22 (values files) | 4.20, 4.21, 4.22 (values files) | 4.20, 4.21, 4.22 (`CLAUDE.md` §10) | Inherits from chart sync |
| CE Helm chart version | `charts/coordination-engine/Chart.yaml`: 1.2.0 | References CE service name only | Deploys via `k8s/` manifests | N/A |
| Operator VERSION | N/A | N/A | Syncs `charts/hub/` via script | `Makefile` line 1: 0.1.10 |
| CE image | `quay.io/tosin2013/openshift-coordination-engine` | Configured via `COORDINATION_ENGINE_URL` | Helm chart reference | N/A |
| MCP image | N/A | `quay.io/takinosh/openshift-cluster-health-mcp` | Deployed via k8s manifest | N/A |
| Operator image | N/A | N/A | N/A | `quay.io/takinosh/kubeheal-operator:v0.1.10` |

> **INFERRED**: There is no automated cross-repo version-lock file or dependency bot that keeps these in sync. The Go `k8s.io` versions already diverge (CE at `v0.33.0`, MCP at `v0.33.7`). Go version also differs (CE 1.27.3, MCP 1.25.0). These are findings, not known-good state.

**What must move together**:
- Dropping an OCP version: update per-version values files in CE + MCP + main platform CLAUDE.md simultaneously (Task 2)
- Renaming a KServe InferenceService: update CE env var default + MCP KServe namespace env + main platform Tekton pipeline references (Task 4)
- Changing an API field: update CE implementation + API-CONTRACT.md + MCP client code (Task 1)
- Major chart change: run sync-operator-chart.sh, bump VERSION, run `make bundle`, tag (Task 3)

---

## Validation Criteria

| Gate | Command | Repo | Reproducible locally? |
|------|---------|------|----------------------|
| CE unit tests | `make test` | openshift-coordination-engine | Yes |
| CE integration tests | `make test-integration` | openshift-coordination-engine | Needs cluster or mock |
| CE E2E | `make test-e2e` / `.github/workflows/e2e-openshift.yaml` | openshift-coordination-engine | No — needs ROSA cluster |
| MCP unit tests | `make test` | openshift-cluster-health-mcp | Yes |
| MCP E2E | `.github/workflows/e2e-openshift.yml` | openshift-cluster-health-mcp | No — needs cluster |
| Operator bundle validate | `make bundle` (runs `operator-sdk generate bundle --overwrite`) | kubeheal-operator | Yes with operator-sdk v1.42.3 |
| Platform E2E | `.github/workflows/validate-pattern.yml` | openshift-aiops-platform | No — needs cluster + secrets |
| API contract | Manual inspection of `API-CONTRACT.md` vs `pkg/clients/coordination_engine.go` | CE + MCP | Yes |

---

## Related Skills

- **`platform-deploy-validate`** (`.claude/skills/platform-deploy-validate/SKILL.md`): deploying the main platform, which creates the CE and MCP server pods this skill's integration points depend on.
- **`adr-lifecycle`** (`.claude/skills/adr-lifecycle/SKILL.md`): when a cross-repo API or architecture change requires a new ADR, that skill covers authoring and indexing it.
- **`github-issue-resolver`** (`.claude/skills/github-issue-resolver/SKILL.md`): when CI fails in any of the three external repos after a cross-repo change.

**Out of scope**: Internal implementation details of each repo (covered by their own CLAUDE.md files). Workshop content (`self-healing-workshop`). The `KubeHeal/docs` repo (Validated Patterns documentation, not platform operations).

---

## Write-Back Rule

When you observe that this skill's repo map, version pins, API endpoints, or task steps diverge from what the repos actually contain — a new MCP commit in `API-CONTRACT.md`, a changed default env var, a new OCP version file, a changed sync exclusion list — update this SKILL.md to match and note the change. Flag the update in your PR description for maintainer review. Never silently work around a stale instruction.
