---
name: platform-deploy-validate
description: Deploy and validate the OpenShift AI Ops Self-Healing Platform on a live cluster. Covers the 18-step deployment workflow (ROSA HA, SNO, and HA topologies), prerequisite setup including submodule initialization, ArgoCD health checks, Tekton validation pipelines, and post-deployment model training.
metadata:
  scope: Makefile, Makefile-common, deploy.sh, ansible/playbooks/operator_deploy_prereqs.yml, scripts/configure-cluster-infrastructure.sh, scripts/post-deployment-validation.sh, tekton/pipelines/
  triggers:
    - Any deployment to a cluster
    - Topology changes (SNO vs HA vs ROSA)
    - Post-deployment validation after a commit lands on main
---

# Platform Deploy & Validate Skill

Covers the full deployment lifecycle of the OpenShift AI Ops Self-Healing Platform: from workstation prerequisites through ArgoCD convergence, Tekton validation pipelines, and model training.

> **Existing guidance**: `CLAUDE.md` §3 (18-step workflow) and `docs/explanation/ai-agent-development-guide.md` §Deployment cover this topic. This skill adds the step-by-step toolchain detail, approval stops, and the missing submodule initialization step that those documents omit. Do not duplicate this skill's content back into those files.

---

## Quick Diagnostics

Run these before starting any deployment work. If a check fails, **stop and reconcile** — do not proceed on stale state.

```bash
# 1. Confirm oc login
oc whoami
# If error: oc login <cluster-api-url> --token=<token>

# 2. Confirm common/ submodule is initialized (most critical omission in existing docs)
ls common/
# If empty: git submodule update --init
# (.gitmodules registers common as validatedpatterns/common.git)

# 3. Confirm values files exist
ls values-global.yaml values-hub.yaml values-secret.yaml
# If missing: cp values-global.yaml.example values-global.yaml  (etc.)

# 4. Confirm repoURL is YOUR fork, not upstream
grep "repoURL" values-global.yaml | head -1
grep "repoURL" values-hub.yaml | head -1
# Must NOT contain "KubeHeal/openshift-aiops-platform" — must be YOUR fork URL

# 5. Confirm Execution Environment image is present
podman images --format '{{.Repository}}:{{.Tag}}' | grep openshift-aiops-platform-ee
# If missing: see Step 3 (Pull EE image) below

# 6. Show cluster topology (read-only)
make show-cluster-info
# Makefile:16 — calls scripts/detect-cluster-topology.sh
# Expected output: "Topology: ha" or "Topology: sno"; "Cluster Platform: rosa" or "ipi"
```

If check 2 (common/ empty) or 3 (values files missing) fails, complete those before any `make operator-deploy` or `make operator-deploy-prereqs` command.

---

## Deployment Workflow

> Source: `CLAUDE.md` §3; `deploy.sh` lines 1–101.

### Pre-deployment setup (Steps 0–3) — no cluster changes

#### Step 0 (optional): Provision a ROSA cluster

> ⛔ **APPROVAL STOP** — creates cloud resources on AWS. Requires explicit human approval.

```bash
# Full HA cluster with GPU (default)
make create-rosa-cluster
# Makefile:8 → bash scripts/create-rosa-cluster.sh

# Single-worker for dev/test
bash scripts/create-rosa-cluster.sh --replicas 1 --no-gpu

# Dry-run preview
bash scripts/create-rosa-cluster.sh --dry-run
```

**Prerequisites**: `rosa` CLI, `ocm` CLI, AWS IAM credentials. Takes 35–45 minutes.

Skip if a cluster already exists.

#### Step 1: Fork and clone

```bash
# Fork at https://github.com/KubeHeal/openshift-aiops-platform then:
git clone https://github.com/YOUR-USERNAME/openshift-aiops-platform.git
cd openshift-aiops-platform
```

#### Step 2: Initialize the common/ submodule

> **This step is absent from `CLAUDE.md` and `docs/explanation/ai-agent-development-guide.md` but is required.** See Known Drift.

```bash
git submodule update --init
# .gitmodules: registers common at https://github.com/validatedpatterns/common.git
# Without this, make operator-deploy-prereqs and make -f common/Makefile * fail.
```

#### Step 3: Install prerequisites (RHEL 9/10 only)

```bash
bash scripts/install-prerequisites-rhel.sh
source ~/.bashrc
```

> `scripts/install-prerequisites-rhel.sh` installs: podman, oc 4.22, kubectl, helm v3.16.4, yq v4.44.6, tkn 0.38.1, ansible-navigator, ansible-builder, Python venv at `~/.venv/aiops-platform`. Source: `CLAUDE.md` §2.

---

### Pre-deployment configuration (Steps 4–7) — no cluster changes

#### Step 4: Log in to the cluster

```bash
oc login <cluster-api-url>
# Example: oc login https://api.cluster.example.com:6443
```

#### Step 5: Create values files

```bash
cp values-global.yaml.example values-global.yaml
cp values-hub.yaml.example values-hub.yaml
cp values-secret.yaml.example values-secret.yaml
```

> **Never commit `values-global.yaml` or `values-secret.yaml`** (`CONTRIBUTING.md` lines 122–124; `.gitignore` pre-configured to block them).

#### Step 6: Update repoURL in both values files

```bash
# In values-global.yaml: change KubeHeal/openshift-aiops-platform to YOUR fork
# In values-hub.yaml: same change
grep "repoURL" values-global.yaml
grep "repoURL" values-hub.yaml
```

`deploy.sh` lines 46–51 checks this and warns if the upstream URL is still present.

#### Step 7: Verify cluster topology

```bash
make show-cluster-info
# Makefile:16-18
```

If output shows `Topology: sno`, edit `values-hub.yaml` before proceeding:
```yaml
cluster:
  topology: "sno"
storage:
  modelStorage:
    storageClass: "gp3-csi"   # not ocs-storagecluster-cephfs on SNO
```

> Source: `values-hub.yaml.example` lines 1–11; `CLAUDE.md` §4 SNO section.

---

### Cluster infrastructure (Step 8) — APPROVAL STOP

> ⛔ **APPROVAL STOP** — installs ODF/MCG, may scale MachineSets. Requires explicit human approval.

```bash
make configure-cluster
# Makefile:12 → bash scripts/configure-cluster-infrastructure.sh
# or via linked script:
bash .claude/skills/platform-deploy-validate/scripts/configure-cluster-infrastructure.sh
```

**HA clusters**: installs full ODF (Ceph + NooBaa); scales MachineSets. Takes 10–15 minutes.
**SNO clusters**: installs MCG-only (NooBaa S3, no Ceph). Skips MachineSet scaling.
**ROSA clusters**: auto-detected; skips MachineSet scaling (use `rosa create machinepool` instead).

Skip ODF if storage already exists: `bash scripts/configure-cluster-infrastructure.sh --skip-odf`

---

### Execution Environment (Step 9) — no cluster changes

```bash
# Option A (recommended): pull pre-built image
podman pull quay.io/takinosh/openshift-aiops-platform-ee:latest
podman tag quay.io/takinosh/openshift-aiops-platform-ee:latest openshift-aiops-platform-ee:latest

# Option B: build locally (requires ANSIBLE_HUB_TOKEN from console.redhat.com)
export ANSIBLE_HUB_TOKEN='your-token-here'
make build-ee
```

> Source: `CLAUDE.md` §3 Step 9.

---

### Prerequisites validation (Step 10) — read-only

```bash
make check-prerequisites
# Makefile:22 → bash scripts/configure-cluster-infrastructure.sh --dry-run
```

---

### Deploy the platform (Steps 11–12) — APPROVAL STOP

> ⛔ **APPROVAL STOP** — creates Kubernetes resources on the cluster. Requires explicit human approval.

#### Step 11: Ansible prerequisites

```bash
ansible-navigator run ansible/playbooks/operator_deploy_prereqs.yml \
  --mode stdout \
  --eei openshift-aiops-platform-ee:latest
```

> `ansible/playbooks/operator_deploy_prereqs.yml` lines 1–40: creates namespaces (`self-healing-platform`, `self-healing-platform-hub`), deploys RBAC, creates secrets, deploys ESO, grants hub-gitops ArgoCD cluster-admin.

This step is **also triggered automatically** by `make operator-deploy` as a prerequisite (once the `common/` submodule is initialized and the `operator-deploy-prereqs` target is defined there).

#### Step 12: Deploy pattern

```bash
make operator-deploy
# Makefile-common:17 → ansible-playbook rhvp.cluster_utils.operator_deploy
```

**What this does**: deploys Validated Patterns Operator; creates Pattern CR; Operator creates ArgoCD Application; ArgoCD deploys all platform components.

Alternatively, use the wrapper script (interactive; prompts for confirmation at each step):
```bash
bash .claude/skills/platform-deploy-validate/scripts/deploy.sh
# deploy.sh lines 76-88: calls make operator-deploy-prereqs then make operator-deploy
```

---

### Wait and sync (Steps 13–14)

```bash
# Wait for ArgoCD Application resource to appear (max 120s)
oc wait --for=jsonpath='{.kind}'=Application \
  application/self-healing-platform -n self-healing-platform-hub --timeout=120s

# If needed, force a hard refresh
oc annotate application self-healing-platform -n self-healing-platform-hub \
  argocd.argoproj.io/refresh=hard --overwrite
```

---

### Validate deployment (Steps 15–16)

```bash
# ArgoCD health check (read-only)
make argo-healthcheck
# Makefile-common:53 → ansible-playbook rhvp.cluster_utils.argo_healthcheck

# Post-deployment validation script (read-only; 8 checks)
bash .claude/skills/platform-deploy-validate/scripts/post-deployment-validation.sh
# scripts/post-deployment-validation.sh line 20: TOTAL_CHECKS=8

# Tekton deployment validation pipeline — APPROVAL STOP (runs tasks on cluster)
tkn pipeline start deployment-validation-pipeline --showlog -n self-healing-platform
# tekton/pipelines/deployment-validation-pipeline.yaml
```

> ⛔ **APPROVAL STOP** for the Tekton pipeline — it creates PipelineRun resources on the cluster.

---

### Model training (Step 17) — APPROVAL STOP

> ⛔ **APPROVAL STOP** — starts compute-intensive Tekton pipelines on the cluster.

```bash
# Anomaly Detector (CPU-based)
tkn pipeline start model-training-pipeline \
  -p model-name=anomaly-detector \
  -p notebook-path=notebooks/02-anomaly-detection/01-isolation-forest-implementation.ipynb \
  -p data-source=prometheus \
  -p training-hours=168 \
  -p inference-service-name=anomaly-detector \
  -p health-check-enabled=true \
  -p git-url=<your-repo-url> \
  -p git-ref=main \
  -n self-healing-platform --showlog

# Predictive Analytics (GPU-based; requires GPU node)
tkn pipeline start model-training-pipeline-gpu \
  -p model-name=predictive-analytics \
  -p notebook-path=notebooks/02-anomaly-detection/05-predictive-analytics-kserve.ipynb \
  -p data-source=prometheus \
  -p training-hours=720 \
  -p inference-service-name=predictive-analytics \
  -p health-check-enabled=true \
  -p git-url=<your-repo-url> \
  -p git-ref=main \
  -n self-healing-platform --showlog
```

Or use the linked trigger script:
```bash
bash .claude/skills/platform-deploy-validate/scripts/trigger-model-training.sh
```

---

## Common Failure Modes

| Symptom | Cause | Correct Response |
|---------|-------|-----------------|
| `make operator-deploy-prereqs: No rule to make target` | `common/` submodule uninitialized (empty dir) | `git submodule update --init` — `.gitmodules` registers the submodule. See Known Drift. |
| `make -f common/Makefile *: No such file or directory` | Same: `common/` empty | `git submodule update --init` |
| `values-global.yaml: No such file or directory` | Values files not created | `cp values-global.yaml.example values-global.yaml` etc. (`deploy.sh` lines 32–44 catches this) |
| ArgoCD app shows `syncStatus: Unknown` | Missing cluster-admin binding for `hub-gitops-argocd-application-controller` | Re-run `ansible-navigator run ansible/playbooks/operator_deploy_prereqs.yml`; verify binding with `oc get clusterrolebinding hub-gitops-argocd-application-controller-cluster-admin` |
| `TooManyOperatorGroups` error | Multiple OperatorGroups in `openshift-operators` namespace | `oc delete operatorgroup jupyter-validator-operatorgroup -n openshift-operators`; wait 60s; verify with `oc get csv -n openshift-operators` |
| ODF install hangs after 15 min | Ceph daemons not reaching Ready on HA cluster | Check `oc get cephcluster -n openshift-storage`; look for node resource pressure; this is expected to take 10–15 min |
| `make show-cluster-info` returns `Topology: unknown` | Not logged in, or `oc` not on PATH | `oc login` first; verify with `oc whoami` |
| SNO deploy fails with OCS CephFS storage class | SNO does not have Ceph; `values-hub.yaml` still set to HA defaults | Set `cluster.topology: sno` and `storage.modelStorage.storageClass: gp3-csi` in `values-hub.yaml` |
| `repoURL still points to upstream` warning | `values-global.yaml` or `values-hub.yaml` still references `KubeHeal/openshift-aiops-platform` | Update both files to YOUR fork URL; `deploy.sh` lines 46–51 warns but does not block |
| ROSA deployment fails on MachineSet scaling | ROSA uses Machine Pools, not MachineSets | Use `rosa create machinepool` or `bash scripts/configure-cluster-infrastructure.sh --rosa`; auto-detected by `scripts/detect-cluster-topology.sh` |
| Tekton model training PipelineRun fails with S3 access error | `model-storage-config` secret has empty credentials | Check `oc get secret model-storage-config -n self-healing-platform`; re-run `operator_deploy_prereqs.yml` to resync ExternalSecrets |

---

## Known Drift

The following items in existing documentation conflict with the current repo state. This skill uses the **authoritative** values and never repeats the stale ones.

| Stale claim | Location | Authoritative source |
|-------------|----------|---------------------|
| `make operator-deploy-prereqs` shown as a standalone `make` target | `CLAUDE.md` (4 occurrences); `docs/explanation/ai-agent-development-guide.md`; `deploy.sh` line 77 | Target lives in uninitialized `common/` submodule (`.gitmodules`). Run `git submodule update --init` first. |
| `make -f common/Makefile operator-deploy` shown as the deployment command | `docs/explanation/ai-agent-development-guide.md` lines 317, 1740+ | `common/` is an empty directory until submodule is initialized. With submodule initialized, use `make operator-deploy` (Makefile-common:17 wraps the same target). |
| Coordination Engine is a Python Flask service at `src/coordination-engine/` | `docs/explanation/ai-agent-development-guide.md` lines 141, 733, 742 | ADR-038 (`docs/adrs/038-go-coordination-engine-migration.md`, accepted 2026-01-07) confirms migration to Go; repo is `KubeHeal/openshift-coordination-engine`. Directory `src/coordination-engine/` does not exist. |
| `PRD.md` at repo root cited as project vision source | `docs/explanation/ai-agent-development-guide.md` lines 49, 647, 688, 703 | File does not exist in this checkout. |
| `python scripts/validate_notebooks.py notebooks/` cited as notebook validation | `docs/explanation/ai-agent-development-guide.md` line 625 | No such file in `scripts/`. Actual entry point: `tests/notebook_tests.py` (`.github/workflows/ci.yml` line 49). |
| `CLAUDE.md` §3 is titled "18-Step Fork-and-Deploy Workflow" but describes 17 steps | `CLAUDE.md` heading | Step count in the body is correct (Steps 0–17); heading says 18. No action needed; steps are correct. |

---

## Version & Dependency Sync

> **INFERRED**: The repo does not have a single version-manifest file. The following surfaces were observed in the inventory and must be kept consistent when upgrading components.

| Surface | File | Current pin (as of commit `6d35c0e7`) |
|---------|------|---------------------------------------|
| OpenShift target versions | `values-hub.yaml.example` line 12; `CLAUDE.md` §10 | 4.20, 4.21, 4.22 |
| Red Hat OpenShift AI | `CLAUDE.md` §1 component table | 2.22.2 |
| KServe | `CLAUDE.md` §1 component table | 1.36.1 |
| OpenShift GitOps (ArgoCD) | `CLAUDE.md` §1 component table | 1.15.4 |
| OpenShift Pipelines (Tekton) | `CLAUDE.md` §1 component table | 1.17.2 |
| GPU Operator | `CLAUDE.md` §1 component table | 24.9.2 |
| oc / kubectl | `scripts/install-prerequisites-rhel.sh` (installs 4.22) | 4.22 |
| helm | `scripts/install-prerequisites-rhel.sh` | v3.16.4 |
| yq | `scripts/install-prerequisites-rhel.sh` | v4.44.6 |
| tkn | `scripts/install-prerequisites-rhel.sh` | 0.38.1 |
| Execution Environment image | `deploy.sh` line 70; `CLAUDE.md` §3 Step 9 | `quay.io/takinosh/openshift-aiops-platform-ee:latest` (floating tag — no digest pin) |
| common/ submodule | `.gitmodules`; `git submodule status` | `f365ecd1b73befb8971192d35c4745463e948e37` |
| GitHub Actions runner versions | `.github/workflows/*.yml` | `actions/checkout@v6`, `actions/setup-python@v6`, `actions/upload-artifact@v7` |

**What must move together when upgrading OpenShift target version**:
1. `values-hub.yaml` → `cluster.version`
2. `CLAUDE.md` §10 version compatibility table
3. `docs/adrs/061-ocp-422-rhoai-35-upgrade-strategy.md` (if a new upgrade ADR is needed — per `CONTRIBUTING.md` lines 113–118)
4. `scripts/install-prerequisites-rhel.sh` CLI version pins

> **INFERRED**: No automated version-sync tooling was observed. The EE image uses a floating `latest` tag with no digest pin — if the image breaks, there is no lockfile to roll back to. This is a finding, not a hygiene note.

---

## Validation Criteria

After a deployment or configuration change:

| Gate | Command | Reproducible locally? |
|------|---------|----------------------|
| ArgoCD app health | `make argo-healthcheck` (Makefile-common:53) | Yes, with `oc login` and ansible-navigator |
| Post-deployment checks (8 checks) | `bash scripts/post-deployment-validation.sh` | Yes, with `oc login` |
| Tekton deployment validation (26 checks) | `tkn pipeline start deployment-validation-pipeline --showlog` | Yes, with `tkn` and `oc login` |
| Notebook tests | `cd tests && python notebook_tests.py` | Yes, locally without cluster |
| Helm lint | `helm lint charts/hub/ -f values-global.yaml -f values-hub.yaml` | Yes, without cluster |
| Full E2E CI | `.github/workflows/validate-pattern.yml` (45-min timeout) | No — requires `OCP_API_URL` and `OCP_TOKEN` GitHub secrets; on PRs, requires `e2e-test` label (workflow line 71) |

---

## Related Skills

- **`adr-lifecycle`** (`.claude/skills/adr-lifecycle/SKILL.md`): when a deployment change requires a new ADR, that skill covers authoring and indexing it.
- **`github-issue-resolver`** (`.claude/skills/github-issue-resolver/SKILL.md`): when the `validate-pattern.yml` CI job fails after a push, use this skill to diagnose the GitHub Actions failure.

**Out of scope for this skill**: ADR authoring, notebook development, MCP server or coordination engine development (those live in external repos), and cluster provisioning details beyond ROSA. See `adr-lifecycle` for ADR work; see `docs/explanation/ai-agent-development-guide.md` for notebook development.

---

## Write-Back Rule

When this skill's instructions diverge from what you observe in the repo — a changed make target name, a new topology flag, a corrected version pin, a fixed script path — update this SKILL.md to match the authoritative repo state and note the change in Known Drift. Flag the update in your PR description for maintainer review. Never silently work around a stale instruction by running an ad-hoc variant of the documented command.
