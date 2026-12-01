---
name: adr-lifecycle
description: Create, update, deprecate, and validate Architectural Decision Records for the OpenShift AI Ops Self-Healing Platform. Covers authoring new ADRs, maintaining the index and implementation tracker, running the status audit, and running cluster-side ADR validation scripts.
metadata:
  scope: docs/adrs/, scripts/audit-adr-status.sh, scripts/run-adr-validation.sh, scripts/validate-31-adrs.sh, scripts/update-tracker-with-evidence.sh
  triggers:
    - Any PR that introduces an architectural change (CONTRIBUTING.md lines 113-118)
    - Weekly CI check via .github/workflows/docs-adr-status-checker.yml (cron Mon 09:00 UTC)
    - Any change to docs/adrs/*.md files
---

# ADR Lifecycle Skill

Covers the full lifecycle of Architectural Decision Records in this repository: authoring, indexing, deprecating, and validating against a live cluster.

> **Existing guidance**: `CONTRIBUTING.md` lines 113–118 and `.github/workflows/docs-adr-status-checker.yml` already define the process at a high level. This skill adds the step-by-step detail and links the validation toolchain. Do not duplicate this skill's content back into those files.

---

## Quick Diagnostics

Run these before doing any ADR work. If a check fails, **stop and reconcile** — do not proceed on stale state.

```bash
# 1. Count actual ADR files
find docs/adrs -name "[0-9][0-9][0-9]-*.md" | wc -l
# Expected: 65 as of commit 6d35c0e7 (2026-12-01). If count differs, the index is stale.

# 2. Confirm index is up to date
grep -c "ADR-" docs/adrs/README.md
# Expected: at least 65 entries. If lower, run Step 4 (Update Index) before authoring.

# 3. Confirm tracker count
head -4 docs/adrs/IMPLEMENTATION-TRACKER.md | grep "Total ADRs"
# Expected: "**Total ADRs**: 54" as of IMPLEMENTATION-TRACKER.md last-updated 2026-03-03.
# As of 2026-12-01 the tracker is known stale (tracks 54, 65 files exist). See Known Drift.

# 4. Find the highest existing ADR number
find docs/adrs -name "[0-9][0-9][0-9]-*.md" -exec basename {} \; | grep -oP '^\d+' | sort -n | tail -1
# Use next integer for a new ADR.

# 5. Verify CI ADR checker workflow exists
test -f .github/workflows/docs-adr-status-checker.yml && echo "CI checker present" || echo "MISSING"
```

If check 1 or 2 diverge significantly, **reconcile the index first** (Step 4) before creating a new ADR.

---

## When to Create an ADR

> Source: `CONTRIBUTING.md` lines 113–118; `.github/pull_request_template.md` ADR Impact section.

Create an ADR for every **significant architectural decision** — a choice that is hard to reverse, affects multiple components, or establishes a pattern others will follow. The PR template asks explicitly:

- "Updated existing ADR: [ADR number and title]"
- "Created new ADR: [ADR number and title]"

Routine implementation work (bug fixes, documentation updates, minor config changes) does not require an ADR.

---

## Step 1 — Author a New ADR

**Prerequisites**: logged into the repo, branch created with `docs/<short-description>` prefix (`CONTRIBUTING.md` lines 81–89).

### 1a. Find the next available number

```bash
find docs/adrs -name "[0-9][0-9][0-9]-*.md" -exec basename {} \; | grep -oP '^\d+' | sort -n | tail -1
# Then use next integer, zero-padded to 3 digits: e.g., 066
```

### 1b. Choose the filename

```
docs/adrs/<NNN>-<short-kebab-case-title>.md
```

Example: `docs/adrs/066-model-serving-autoscaling-policy.md`

### 1c. Write the file — required sections

There is no template file in this repository (`CONTRIBUTING.md` says "follow the existing format"). Model your ADR on a recent one, e.g. `docs/adrs/065-baremetal-agent-based-install-compatibility.md`. The minimum structure observed across all 65 ADRs:

```markdown
# ADR-<NNN>: <Title>

## Status

<Proposed | Accepted | Deprecated | Superseded>

## Date

<YYYY-MM-DD>

## Context

<What problem or question requires a decision. Cite any relevant prior ADRs.>

## Decision

<The choice made, with rationale.>

## Consequences

<What becomes easier, what becomes harder, what risks are introduced.>
```

Optional sections seen in existing ADRs: `## Implementation Notes`, `## Related ADRs`, `## References`.

**Valid status values** (enforced by `.github/workflows/docs-adr-status-checker.yml` lines 164–170): `Proposed`, `Accepted`, `Deprecated`, `Superseded`, `Draft`.

### 1d. If deprecating or superseding an older ADR

The CI checker (`docs-adr-status-checker.yml` lines 42–56) requires:
1. A deprecation banner at the **top** of the file (before the `# ADR-…` heading):
   ```
   > **⚠️ DEPRECATED**: This ADR describes a superseded approach. See [ADR-NNN](./NNN-new-approach.md)
   ```
2. A link to the replacement ADR somewhere in the file body.

---

## Step 2 — Update the ADR Index

> Source: `CONTRIBUTING.md` lines 116–118; `.github/workflows/docs-adr-status-checker.yml` lines 65–93.

**File**: `docs/adrs/README.md`

The CI checker verifies that every numbered ADR file appears in `docs/adrs/README.md`. Add a row to the existing table:

```markdown
| [ADR-NNN](NNN-short-title.md) | <Title> | <Status> | <YYYY-MM-DD> | <Optional notes> |
```

Match the existing column order in `docs/adrs/README.md`. Do not add blank rows or change column order — the CI checker parses this table.

---

## Step 3 — Run the Local Status Audit (No Cluster Required)

This script lives at `scripts/audit-adr-status.sh` and is linked in this skill's `scripts/` directory.

```bash
# Run from repo root
bash .claude/skills/adr-lifecycle/scripts/audit-adr-status.sh
```

**What it does** (`scripts/audit-adr-status.sh` lines 34–76): scans every `docs/adrs/[0-9][0-9][0-9]-*.md`, extracts status keywords, counts by category, and writes a markdown report to `docs/adrs/audit-reports/status-scan-<date>.md`.

**⚠️ Hardcoded path**: `scripts/audit-adr-status.sh` line 7 sets `ADR_DIR="/home/lab-user/openshift-aiops-platform/docs/adrs"`. This path **will not match** unless you are user `lab-user`. The script will fail silently or error on a different user's checkout.

**Workaround until fixed**: invoke with an overridden variable or edit locally (do not commit the edit):
```bash
ADR_DIR="$(pwd)/docs/adrs" bash scripts/audit-adr-status.sh
```

**Expected output**: a summary table (Implemented, In Progress, Accepted, Deprecated, Superseded counts) written to `docs/adrs/audit-reports/status-scan-<date>.md`.

---

## Step 4 — Update the Implementation Tracker

> Source: `docs/adrs/IMPLEMENTATION-TRACKER.md`; `scripts/update-tracker-with-evidence.sh`.

`docs/adrs/IMPLEMENTATION-TRACKER.md` maintains per-ADR implementation status, verification date, MCP score, and evidence. It is a manually maintained file with a known stale count (see Known Drift).

**For a new ADR** (no cluster validation yet): add a row manually to the tracker table with status `📋 Accepted` and leave Verification Date and Evidence blank.

**After cluster validation** (requires `results/` directory to exist — see Known Drift):

```bash
# Preview changes without writing
bash .claude/skills/adr-lifecycle/scripts/update-tracker-with-evidence.sh --dry-run

# Apply changes
bash .claude/skills/adr-lifecycle/scripts/update-tracker-with-evidence.sh
```

> `scripts/update-tracker-with-evidence.sh` lines 9–10 reads from `$PROJECT_ROOT/results/sno-complete.json`. This directory does not currently exist. Create it first (see Known Drift).

---

## Step 5 — Run Cluster-Side ADR Validation (Requires Live Cluster)

> ⛔ **APPROVAL STOP** — the commands below connect to and query a live OpenShift cluster. Confirm cluster identity and obtain explicit human approval before running.

Two scripts are available, linked from this skill's `scripts/` directory.

### Single-cluster validation

```bash
# Must be logged in first: oc login <api-url> --token=<token>
bash .claude/skills/adr-lifecycle/scripts/run-adr-validation.sh --cluster sno
# or
bash .claude/skills/adr-lifecycle/scripts/run-adr-validation.sh --cluster ha
```

> `scripts/run-adr-validation.sh` lines 20–42: requires `oc login` and `jq`. Writes JSON results to `results/<cluster-name>-complete.json`. That directory does not currently exist; create it at the repo root first: `mkdir -p results`.

### Multi-cluster orchestration

```bash
# Requires SNO_TOKEN, SNO_SERVER, HA_TOKEN, HA_SERVER env vars
export SNO_TOKEN="sha256~..."
export HA_TOKEN="sha256~..."
bash .claude/skills/adr-lifecycle/scripts/validate-31-adrs.sh --sno-only   # or --ha-only or both
```

> `scripts/validate-31-adrs.sh` lines 19–23 contain hardcoded default server URLs for a development lab. Override via environment variables as shown. The script name says "31 ADRs" but validates all implemented ADRs present in `validators/` (the name is from an earlier count).

**After validation**, generate the markdown report:

```bash
mkdir -p results  # if not present
python3 .claude/skills/adr-lifecycle/scripts/generate-validation-report.py
```

---

## Common Failure Modes

| Symptom | Cause | Correct Response |
|---------|-------|-----------------|
| CI `docs-adr-status-checker` fails with "Missing deprecation banner" | Deprecated ADR lacks the `> **⚠️ DEPRECATED**:` banner at top of file | Add banner per `docs-adr-status-checker.yml` lines 42–56 format; do not suppress the CI check |
| CI fails with "ADR not found in README.md index" | New ADR file created but `docs/adrs/README.md` not updated | Add row to README.md index table (Step 2); verify the ADR number format matches |
| CI fails with "Invalid status" | Status field uses a non-canonical word (e.g. "Complete", "Done") | Change to one of: `Proposed`, `Accepted`, `Deprecated`, `Superseded`, `Draft` (source: `docs-adr-status-checker.yml` lines 164–170) |
| `audit-adr-status.sh` errors with "No such file or directory" | Hardcoded `/home/lab-user/` path in `scripts/audit-adr-status.sh` line 7 | Use `ADR_DIR="$(pwd)/docs/adrs" bash scripts/audit-adr-status.sh` — do not auto-fix by committing an edit to the script without review |
| `update-tracker-with-evidence.sh` errors "results/sno-complete.json not found" | `results/` directory does not exist | Run `run-adr-validation.sh` first to generate JSON; create `results/` with `mkdir -p results` |
| ADR count in IMPLEMENTATION-TRACKER.md does not match filesystem | Tracker was not updated when ADRs 055–065 were added | Do not regenerate the tracker automatically; update the row count header manually after reconciling each new row |
| `validate-31-adrs.sh` connects to wrong cluster | Default server URLs in lines 19–23 point to a lab environment | Always pass `--sno-token`, `--ha-token`, `SNO_SERVER`, `HA_SERVER` explicitly |

---

## Known Drift

The following items in existing documentation conflict with current repo state. This skill uses the **authoritative** values listed here and never repeats the stale ones.

| Stale claim | Location | Authoritative source |
|-------------|----------|---------------------|
| "29+ Architectural Decision Records" | `docs/explanation/AGENTS.md` line 147 | Filesystem: 65 ADR files as of commit `6d35c0e7` |
| IMPLEMENTATION-TRACKER.md says 54 ADRs | `docs/adrs/IMPLEMENTATION-TRACKER.md` line 4 | Filesystem: 65 files; tracker has not been updated for ADRs 055–065 |
| `ADR_DIR="/home/lab-user/openshift-aiops-platform/docs/adrs"` | `scripts/audit-adr-status.sh` line 7 | Hardcoded dev-environment path; use `$(pwd)/docs/adrs` override |
| `results/` directory | `scripts/run-adr-validation.sh` line 11, `scripts/update-tracker-with-evidence.sh` line 9 | Directory does not exist in this checkout; must be created before validation |
| ADR-TO-AUTOMATION-MAPPING.md references `docs/adrs/029` for two different ADRs | `docs/adrs/ADR-TO-AUTOMATION-MAPPING.md` rows for "Multi-Cluster" and "Disaster Recovery" | Both cite ADR-029; likely copy-paste error; check the actual ADR numbers before trusting that mapping |

---

## Version & Dependency Sync

This skill has no compiled artifacts or lockfiles. The surfaces that must stay in sync:

| Surface | File | What to check |
|---------|------|----------------|
| ADR index | `docs/adrs/README.md` | Every `docs/adrs/[0-9][0-9][0-9]-*.md` file has a row (CI enforces) |
| ADR count header | `docs/adrs/IMPLEMENTATION-TRACKER.md` line 4 | Must equal `find docs/adrs -name "[0-9][0-9][0-9]-*.md" | wc -l` |
| CI status checker | `.github/workflows/docs-adr-status-checker.yml` | Valid status words: `Proposed`, `Accepted`, `Deprecated`, `Superseded`, `Draft` (lines 164–170) |
| Validator coverage | `validators/*.sh` | Each script covers a subset of ADRs; `docs/adrs/ADR-VALIDATION-SYSTEM.md` maps ADRs to modules |
| Validator-to-ADR mapping | `docs/adrs/ADR-VALIDATION-SYSTEM.md` | Update when adding a new implemented ADR that should be cluster-validated |

---

## Validation Criteria

After creating or updating an ADR:

1. **Local**: `pre-commit run --all-files` passes (`.cursorrules` lines 14–19). This runs trailing-whitespace and end-of-file fixers.
2. **Local**: `ADR_DIR="$(pwd)/docs/adrs" bash scripts/audit-adr-status.sh` completes with no errors.
3. **CI** (runs automatically on push to `main` or PR touching `docs/adrs/**`): `.github/workflows/docs-adr-status-checker.yml` — checks deprecation banners, index consistency, numbering, duplicate numbers, status field validity.
4. **CI** (cannot be reproduced locally without a live cluster): `.github/workflows/validate-pattern.yml` — cluster-side health checks. These require `OCP_API_URL` and `OCP_TOKEN` secrets and only run when configured.

---

## Related Skills

- **`platform-deploy-validate`** (`.claude/skills/platform-deploy-validate/SKILL.md`): when an ADR mandates a deployment change, that skill covers running the affected make targets and Tekton pipelines.
- **`github-issue-resolver`** (`.claude/skills/github-issue-resolver/SKILL.md`): when the ADR status CI check fails in a PR, use this skill to diagnose and fix the workflow failure.

**Out of scope for this skill**: deployment operations, model training, cluster infrastructure changes, and ArgoCD management. See `platform-deploy-validate` for those.

---

## Write-Back Rule

When this skill's instructions diverge from what you observe in the repo — a changed script path, a new valid status word, a corrected ADR count — update this SKILL.md to match the authoritative repo state and add a note to the Known Drift section explaining what changed and when. Flag the update in your PR description so a maintainer can review it. Never silently work around a stale instruction.
