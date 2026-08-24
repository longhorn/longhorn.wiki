# Rancher Chart Generation and Release

Internal runbook for packaging Longhorn into the Rancher Apps & Marketplace (`rancher/charts`) and mirroring images (`rancher/artifact-mirror`).

> **User-facing Helm charts** (charts.longhorn.io / Artifact Hub) are published separately from [longhorn/charts](https://github.com/longhorn/charts). This page covers **Rancher Marketplace** charts only.

## Related docs

- [Release Flow](https://github.com/longhorn/longhorn/wiki/Release-Flow) — overall Longhorn release; Rancher Chart stop rules
- [Release Regular Tasks](https://github.com/longhorn/longhorn/wiki/Release-Regular-Tasks) — which Rancher branches to target
- [rancher/charts Wiki](https://github.com/rancher/charts/wiki) — Chart owner / OOB release process
- RELEASE issue template section **Rancher Charts** (example: [v1.12.1 #13505](https://github.com/longhorn/longhorn/issues/13505))

## Overview

For each Longhorn GA (and supported patch), the owner:

1. Mirrors Longhorn images into the `rancher` org (`rancher/artifact-mirror`).
2. Generates **`longhorn`** and **`longhorn-crd`** packages on each active `dev-v2.X` branch of `rancher/charts`.
3. Opens PRs, gets review + QA (install / uninstall / upgrade).
4. Coordinates release from `dev-v2.X` into production Marketplace branches with the Rancher release team.

Upstream source for every package is the chart published in [longhorn/charts](https://github.com/longhorn/charts) (`charts/longhorn` at a release commit), not the live `longhorn/longhorn` tree.

```text
longhorn/charts (vX.Y.Z commit)
        │
        ▼
rancher/charts packages/  ──make prepare/patch/charts──►  assets/ + charts/ + index.yaml
        │
        ▼
PR → merge to dev-v2.X → QA → OOB/batch release → Apps & Marketplace
```

Image path used by Marketplace charts:

```text
longhornio/<image>  →  rancher/mirrored-longhornio-<image>
```

## Preconditions

Before starting:

- [ ] Longhorn GA (or target RC, if intentionally packaging an RC) is published.
- [ ] Chart for that version exists on [longhorn/charts](https://github.com/longhorn/charts) (usually via [Release Charts on Demand](https://github.com/longhorn/charts/actions/workflows/release-ondemand.yml)).
- [ ] Record the **upstream commit SHA** on `longhorn/charts` for that release (example for v1.12.1: `3d8e92c88396a53591eef3b0859a759a336c57ed`).
- [ ] Confirm which Rancher `dev-v2.X` branches are in scope (see [Release Regular Tasks](https://github.com/longhorn/longhorn/wiki/Release-Regular-Tasks); do not target EOL / maintenance-only lines).

### Versioning

Rancher chart version format:

```text
{prefix}.{minor}.{patch}+up{longhornVersion}
```

Examples:

| Rancher branch | Prefix | Example (Longhorn 1.12.1) |
|---|---|---|
| `dev-v2.12` | `107` | `107.4.0+up1.12.1` |
| `dev-v2.13` | `108` | `108.4.0+up1.12.1` |
| `dev-v2.14` | `109` | `109.4.0+up1.12.1` |
| `dev-v2.15` | `110` | `110.1.0+up1.12.1` |

Rules of thumb:

- **Prefix** is fixed per Rancher major line (`2.12` → `107`, `2.13` → `108`, …).
- For a **new Longhorn minor** on an existing Rancher line, bump the Rancher chart **minor** (e.g. `107.3.2+up1.11.3` → `107.4.0+up1.12.1`).
- For a **Longhorn patch** on the same series, bump the Rancher chart **patch** (e.g. `107.3.1` → `107.3.2`).
- Always ship **matching** `longhorn` and `longhorn-crd` versions.

`package.yaml` stores only the Rancher prefix version (`version: 107.4.0`). The `+up1.12.1` suffix is applied when charts are built from upstream `appVersion` / chart version.

## Step 1 — Mirror images (`rancher/artifact-mirror`)

Marketplace values and `questions.yaml` must use `rancher/mirrored-longhornio-*` images. Add tags for the new Longhorn release before or in parallel with chart PRs.

1. Clone [rancher/artifact-mirror](https://github.com/rancher/artifact-mirror) and branch from `master`.
2. Update `config.yaml`: add the new tags under each relevant `longhornio/*` artifact (manager, engine, ui, instance-manager, share-manager, backing-image-manager, CSI sidecars, support-bundle-kit, etc.). Include any **new** sidecar / kit tags introduced by this Longhorn release.
3. Update `regsync.yaml` accordingly (follow the same pattern as the previous Longhorn PR).
4. Open a PR (example: [artifact-mirror#1447](https://github.com/rancher/artifact-mirror/pull/1447) for v1.12.1).
5. After merge, confirm images are pullable from the mirrored locations.

Link the mirror PR from every `rancher/charts` PR description.

## Step 2 — Generate charts (`rancher/charts`)

Repeat this section for **each** active `dev-v2.X` branch. Commands below use Rancher **2.12** / Longhorn **1.12.1** as the example (`107.4.0+up1.12.1`).

### 2.1 Branch setup

```bash
git clone https://github.com/rancher/charts.git
cd charts
git fetch origin
git checkout -b dev-v2.12-lh-1.12.1 origin/dev-v2.12
```

Fork + push to your fork when opening the PR.

### 2.2 Create or update packages

Package layout:

```text
packages/longhorn/
├── longhorn/
│   └── longhorn-1.12/
│       ├── package.yaml
│       └── generated-changes/
└── longhorn-crd/
    └── longhorn-1.12/
        ├── package.yaml
        └── generated-changes/
```

**New Longhorn minor** (e.g. introduce `longhorn-1.12/`):

1. Copy the previous series directory (e.g. `longhorn-1.11/`) to `longhorn-1.12/` for both `longhorn` and `longhorn-crd`.
2. Edit both `package.yaml` files:

```yaml
url: https://github.com/longhorn/charts.git
subdirectory: charts/longhorn
commit: <longhorn/charts commit SHA for this release>
version: 107.4.0
doNotRelease: false
```

**Patch within an existing series** (e.g. 1.11.2 → 1.11.3):

1. Keep the existing `longhorn-1.11/` directories.
2. Bump `commit` and `version` in both `package.yaml` files only; then re-run prepare / patch / charts.

Use the correct **prefix** for the branch you are on (`107` on `dev-v2.12`, `108` on `dev-v2.13`, …).

### 2.3 Prepare working charts

Scope `PACKAGE` to avoid touching other in-flight charts:

```bash
PACKAGE=longhorn/longhorn/longhorn-1.12 make prepare
PACKAGE=longhorn/longhorn-crd/longhorn-1.12 make prepare
```

This materializes working copies under `packages/.../charts/`.

### 2.4 Apply Longhorn Marketplace customizations

Edit files under `packages/.../charts/` **only**. Do not hand-edit published trees under repo-root `charts/` or `assets/` (they are regenerated by `make charts`).

Do **not** hand-edit `generated-changes/` as the primary workflow; change the working chart, then run `make patch`.

#### Main chart (`longhorn`)

Typical changes vs upstream:

1. **`Chart.yaml` annotations** for Apps & Marketplace, for example:
   - `catalog.cattle.io/auto-install: longhorn-crd=match`
   - `catalog.cattle.io/certified: rancher`
   - `catalog.cattle.io/display-name: Longhorn`
   - `catalog.cattle.io/kube-version`
   - `catalog.cattle.io/namespace: longhorn-system`
   - `catalog.cattle.io/rancher-version` — must match this Rancher line, e.g. `'>= 2.12.0-0 < 2.13.0-0'`
   - `catalog.cattle.io/upstream-version: 1.12.1`
   - `catalog.cattle.io/type: cluster-tool`
   - Icon: `file://assets/logos/longhorn.png` (not the upstream CNCF URL)
2. **`values.yaml`**: rewrite every `longhornio/<name>` repository to `rancher/mirrored-longhornio-<name>` (and CSI / support-bundle images likewise). Keep tags aligned with the Longhorn release.
3. **`questions.yaml`**: same mirrored image defaults for the Rancher UI.
4. **`app-readme.md` / `README.md`**: keep Marketplace-facing notes consistent with the previous Longhorn package on this branch.

#### CRD chart (`longhorn-crd`)

Same upstream chart URL/subdirectory/commit, but the package is reduced to CRDs:

1. **`Chart.yaml`**: name `longhorn-crd`, hidden annotation (`catalog.cattle.io/hidden: "true"`), description for CRD install, version `107.4.0+up1.12.1`.
2. **`generated-changes/exclude/`**: exclude non-CRD templates and Marketplace-only files that must not ship in the CRD chart (copy the exclude set from the previous Longhorn CRD package and adjust if upstream added/removed templates).
3. Keep CRD-related templates (`crds.yaml`, helpers, roles as required by the existing pattern).

When introducing a **new** Longhorn minor package directory, copying `generated-changes` from the previous series and then re-running prepare/patch is the usual approach; fix up only what upstream changed.

### 2.5 Patch and build

```bash
PACKAGE=longhorn/longhorn/longhorn-1.12 make patch
PACKAGE=longhorn/longhorn-crd/longhorn-1.12 make patch
make clean

PACKAGE=longhorn/longhorn/longhorn-1.12 make charts
PACKAGE=longhorn/longhorn-crd/longhorn-1.12 make charts
```

`make charts` updates:

- `assets/longhorn/*.tgz` and `assets/longhorn-crd/*.tgz`
- `charts/longhorn/<version>/` and `charts/longhorn-crd/<version>/`
- `index.yaml`

### 2.6 `release.yaml`

List **only** the versions introduced by this PR (CI uses this file):

```yaml
longhorn:
  - 107.4.0+up1.12.1
longhorn-crd:
  - 107.4.0+up1.12.1
```

### 2.7 Validate locally (recommended)

```bash
make validate
```

Fix any validation / `release.yaml` issues before pushing.

### 2.8 Commits

Preferred split (matches existing Longhorn PRs):

1. **`make prepare/patch`** — `package.yaml` + `generated-changes/` (+ working charts if committed by your flow)
2. **`make charts`** — `assets/`, `charts/`, `index.yaml`, `release.yaml`

Example messages:

```text
make prepare/patch

release Longhorn v1.12.1 into Rancher 2.12
Longhorn 13505

Signed-off-by: Your Name <you@suse.com>
```

```text
make charts

release Longhorn v1.12.1 into Rancher 2.12
Longhorn 13505

Signed-off-by: Your Name <you@suse.com>
```

### 2.9 Open the PR

Title pattern:

```text
[dev-v2.12] longhorn 107.4.0+up1.12.1 add
```

Body pattern:

```text
Release Longhorn v1.12.1 into Rancher 2.12

Longhorn https://github.com/longhorn/longhorn/issues/<RELEASE-ISSUE>

Signed-off-by: ...

cc @innobead @derekbit @rebeccazzzz @roger-ryao @chriscchien

Image mirroring:
https://github.com/rancher/artifact-mirror/pull/<N>
```

Request review from Longhorn maintainers familiar with Rancher charts. Ensure **Build / Validate** is green.

Repeat for each active branch (adjust branch name, prefix, and `catalog.cattle.io/rancher-version`).

Reference PRs for v1.12.1:

- [charts#8647](https://github.com/rancher/charts/pull/8647) — `dev-v2.12`
- [charts#8643](https://github.com/rancher/charts/pull/8643) — `dev-v2.13`
- [charts#8626](https://github.com/rancher/charts/pull/8626) — `dev-v2.14`
- [charts#8607](https://github.com/rancher/charts/pull/8607) — `dev-v2.15`

## Step 3 — QA

On a Rancher Manager version matching the chart line (e.g. Rancher `v2.12.x` for `107.*`):

- [ ] Fresh install of the new `longhorn` chart from Apps & Marketplace (or the PR chart repo if testing pre-merge)
- [ ] Uninstall
- [ ] Upgrade from the previous Marketplace Longhorn chart on that line (e.g. `107.3.2+up1.11.3` → `107.4.0+up1.12.1`)

Post results on the charts PR (same checklist style as prior releases). Get QA sign-off before release scheduling.

## Step 4 — Release to Marketplace

After merge to `dev-v2.X`:

1. Request an Out-of-Band (or batch) charts release in `team-rancher-release-coordination`, including exact versions:

   ```text
   Charts and Date to be released:
   Specific versions to be released:
   - 107.4.0+up1.12.1
   - 107.4.0+up1.12.1   # longhorn-crd
   ```

2. Follow the Rancher [OOB / release wiki](https://github.com/rancher/charts/wiki): release team opens forward-port / release PRs from `dev` to the production release branches.
3. Confirm the chart appears in Apps & Marketplace for that Rancher version.

## Step 5 — Close the Longhorn RELEASE checklist

On the Longhorn RELEASE issue, complete the **Rancher Charts** section, for example:

- [ ] Prepare Rancher Chart on active `rancher/charts` branches
- [ ] `rancher/artifact-mirror` (or legacy image-mirror) update
- [ ] Verify install & upgrade

## Checklist (copy/paste)

```text
## Pre
- [ ] longhorn/charts commit SHA for vX.Y.Z noted
- [ ] Active Rancher dev-v2.X branches identified

## Images
- [ ] artifact-mirror PR opened / merged
- [ ] Mirrored tags pullable

## Per Rancher branch (2.12 / 2.13 / …)
- [ ] package.yaml commit + version set (longhorn + longhorn-crd)
- [ ] make prepare / customize / make patch / make charts
- [ ] release.yaml lists only this PR's versions
- [ ] make validate clean
- [ ] PR opened; CI green; reviewers + QA notified

## QA
- [ ] Fresh install
- [ ] Uninstall
- [ ] Upgrade from previous Marketplace chart

## Release
- [ ] OOB/batch requested with exact versions
- [ ] Live in Apps & Marketplace
- [ ] RELEASE issue Rancher Charts checkboxes done
```

## Policy reminders

- After Longhorn `v<x.y.0>` ships, stop releasing Rancher charts for `v<x.y-1.z>` ([Release Flow](https://github.com/longhorn/longhorn/wiki/Release-Flow)).
- Do not target Rancher EOL or maintenance-only branches ([Release Regular Tasks](https://github.com/longhorn/longhorn/wiki/Release-Regular-Tasks)).
- Chart generation stays largely manual by design; image mirroring is separate and automated where possible (see historical discussion in [#7023](https://github.com/longhorn/longhorn/issues/7023)).

## References

- Example release coordination: [longhorn#13505](https://github.com/longhorn/longhorn/issues/13505)
- Example prior chart PR + QA comment style: [rancher/charts#8114](https://github.com/rancher/charts/pull/8114)
- Rancher charts build tooling: [rancher/charts-build-scripts](https://github.com/rancher/charts-build-scripts)
