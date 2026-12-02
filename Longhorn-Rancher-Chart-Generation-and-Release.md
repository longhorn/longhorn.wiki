# Since Rancher v2.16

## Overview

For Rancher 2.16 and later, the Rancher charts `longhorn` and `longhorn-crd` are no longer copied into `rancher/charts` by hand. The Longhorn repository `longhorn/charts` makes them from a release commit and sends them to a staging registry. `rancher/charts` then ships them and adds them to its `staging` branch.

The workflow is `.github/workflows/stage-charts.yaml` in `longhorn/charts` (name in the UI: **Stage the charts in the Rancher catalog**). It runs only when you start it by hand.

```text
Longhorn release is done and marked as stable.
(tag longhorn-X.Y.Z on longhorn/charts, images mirrored to Rancher)
        |
        v
You start the stage-charts workflow
(command or UI)
        |
        v
Check the release
(commit is on a release branch, appVersion is the expected one)
        |
        v
Prepare the charts
(prepare-charts.sh makes longhorn and longhorn-crd for Rancher)
        |
        v
Work out the version - 1XY.Z.W+upA.B.C
(given by you, or worked out by cargueiro)
        |
        v
dry-run = true  ---->  Skip `stamp, check, check images, package` (nothing is pushed)
        |
  dry-run = false
        v
Stamp, check, check images, package, push to stgregistry.suse.com/rancher/catalog
        |
        v
rancher/charts: chart-staged workflow opens a pull request against `staging`
        |
        v
Checks pass: the pull request is approved and merged by the automation
        |
        v
The chart is in the `staging` branch of rancher/charts
```

The two charts `longhorn` and `longhorn-crd` are released together as one family `longhorn` with one version.

## Before You Start

1. **The Longhorn release exists** on `longhorn/charts`:
   The release branch (for example, `v1.12.x`) has the commit `release: v1.12.2`, and the chart-releaser tag `longhorn-1.12.2` points to it.
2. **The images are mirrored.**: 
   Every image of the release must exist as `rancher/mirrored-longhornio-<image>:<tag>` in the Rancher images registry. The workflow checks this (`check-pushed-dependencies`) before it packages anything, and fails if one is missing.
3. **The Rancher minor is 2.16 or later**:
   The default is `2.16`. Cargueiro does not work out versions for Rancher 2.15 and earlier.

## Dry Run

Always do a dry run first. It does everything except the push and the dispatch to `rancher/charts`, so it shows the version, the checks, and the archives.

### Using the command

```
gh workflow run stage-charts.yaml --repo longhorn/charts --ref master \
  -f commit=f07a21e4aaa9a3364368f8e210a1637813eac213 \
  -f app-version=v1.12.2 \
  -f release-type=release \
  -f version=111.1.0+up1.12.2 \
  -f dry-run=true \
  -f debug=true
```

`--ref` is the branch the workflow file and the script are taken from. Both `master` and the default branch (`v1.13.x`) have the workflow today. Use the one with the latest version, and the same one in the UI (**Use workflow from**).

### Using the UI

<img width="951" height="764" alt="staging-charts-workflow" src="https://github.com/user-attachments/assets/2f151f43-5618-4973-be2e-2d7062a31d05" />

The screenshot shows the **Actions** page of the workflow with the **Run workflow** form open.

1. Open <https://github.com/longhorn/charts/actions/workflows/stage-charts.yaml>. The page title is **Stage the charts in the Rancher catalog**, and the list below it shows the earlier runs.
2. Click the green **Run workflow** button (on the right, above the run list). The form in the screenshot opens.
3. **Use workflow from**:
   Choose the branch that has the workflow. The screenshot uses `master`. The default branch (`v1.13.x`) has the same workflow.
4. Fill in the fields from top to bottom (the next section explains each one):
   - **commit**: the full 40-character SHA of the release commit.
   - **app-version**: the appVersion of that commit, for example `v1.12.2`.
   - **release-type**: `release` or `rc` (a drop-down list).
   - **rc-number**: the number of the candidate, used only for `rc`.
   - **rancher-version**: the Rancher minor, `2.16`.
   - **kube-version**: the Kubernetes range, with both bounds. Please match the Rancher version, for example, Rancher v2.16: [v1.35 to v1.37](https://www.suse.com/suse-rancher/support-matrix/all-supported-versions/rancher-v2-15-4/)
   - **version**: the chart version of the release, for example `111.1.0+up1.12.2`.
   - **dry-run**: checked for a dry run. Uncheck it for the real run.
   - **debug**: checked for more logs.
5. Click the green **Run workflow** button at the bottom of the form, then open the new run from the list.

In the screenshot, `dry-run` and `debug` are checked and `version` is empty. With `version` empty, cargueiro works the chart version out and only adds 1 to the last number, so it would give `111.0.x+up1.12.2-rc.1` and not `111.1.0+up1.12.2-rc.1`. Fill in `version` as in Step 2.

### The inputs

The table follows the order of the form.

| Input | Required | Default | What to enter |
|---|---|---|---|
| `commit` | yes | | Full SHA of the release commit, for example `f07a21e4aaa9a3364368f8e210a1637813eac213` |
| `app-version` | yes | | The `appVersion` of `charts/longhorn/Chart.yaml` at that commit, for example `v1.12.2` (or `v1.13.1-rc1`) |
| `release-type` | yes | `release` | `release` stages the appVersion as it is. `rc` makes a release candidate of it (`v<A.B.C>-rc.<number>`) |
| `rc-number` | no | `1` | Number of the candidate, used only for `rc`: 1 for the first, 2 or more for the ones made to test or fix |
| `rancher-version` | no | `2.16` | The Rancher minor the charts are for |
| `kube-version` | no | `>= 1.34.0-0 < 1.37.0-0` | The Kubernetes versions this release supports on that Rancher, with both bounds |
| `version` | no | empty | Chart version of the release, **without** a suffix, for example `111.1.0+up1.12.2`. For `rc`, `-rc.<rc-number>` is added to it. Empty: cargueiro works it out |
| `dry-run` | no | checked (`true`) | Checked: stamp, check and package only. Unchecked: the real run |
| `debug` | no | unchecked (`false`) | Checked: more logs (tools, files, diffs, the commit and its branches). No log holds a secret |

### What to check in the dry run

- Step **Check the release**: the commit, its branches (`origin/v1.12.x`), and the `appVersion` match what you expected.
- Step **Work out the chart version**:
   The line `chart version: ...` is the version you want. If you gave `version`, the log also shows what the `cargueiro` tool would have picked.
- Step **Stamp, check and package the charts (dry run)**: 
   `check chart` passes, the `check-pushed-dependencies` group passes (all images exist), and both archives are listed, for example `longhorn-111.1.0+up1.12.2-rc.1.tgz` and `longhorn-crd-111.1.0+up1.12.2-rc.1.tgz`.
- The real step **Stamp, check, package and push the charts, and start the shipping** is **skipped**.

## Stage a Release Candidate

To test the flow, or before a formal release, make a release candidate. Use the same inputs, with `release-type=rc`:

```
gh workflow run stage-charts.yaml --repo longhorn/charts --ref master \
  -f commit=f07a21e4aaa9a3364368f8e210a1637813eac213 \
  -f app-version=v1.12.2 \
  -f release-type=rc \
  -f rc-number=1 \
  -f version=111.1.0+up1.12.2 \
  -f dry-run=true
```

- The `appVersion` of the two charts becomes `v1.12.2-rc.1`, and the chart version becomes `111.1.0+up1.12.2-rc.1`.
- For a second candidate, use `rc-number=2`. The image tags are not changed: the chart still points to the images named in `values.yaml`.
- Longhorn writes a candidate as `v1.13.1-rc1` on the release branch, and cargueiro wants `-rc.1`. The script handles it: with `release-type=rc`, any `-rcN` or `-rc.N` suffix of the appVersion is replaced, and a release such as `v1.12.2` gets one.
- A candidate and its final version share the counter, so after `111.1.0+up1.12.2-rc.1` the final is `111.1.0+up1.12.2`.
- Candidates are staged, but they are not released to production **(unverified)**.

## QA Validation

Before releasing the GA version, QA should validate the RCs.

1. When the `chart-staged` pull request is merged, the RC is in the `staging` branch of `rancher/charts`. QA validates it.
2. If QA finds a problem, fix it in `longhorn/charts` or the local forked `xxxx/charts`, and stage the next RC with the next number (`rc-number=2`). Never reuse an RC number.
4. When QA is done, stage the GA chart with `release-type=release` and the same `version` (`111.1.0+up1.12.2`).
3. Withdraw the RCs of that version (next section).

RCs are not released to production: `cargueiro release` leaves out versions that end in `-rc.N`.

## The Real Run

When the dry run is green, start the same command with `dry-run=false`.

### Using the command

```
gh workflow run stage-charts.yaml --repo longhorn/charts --ref master \
  -f commit=f07a21e4aaa9a3364368f8e210a1637813eac213 \
  -f app-version=v1.12.2 \
  -f release-type=release \
  -f version=111.1.0+up1.12.2 \
  -f dry-run=false
```

### Using the UI

Do the same as in the dry run, and **uncheck** `dry-run` (the first checkbox at the bottom of the form) before you click the final **Run workflow** button.

This is **not reversible**: the charts are pushed to `stgregistry.suse.com/rancher/catalog`, and a version that is pushed stays there.

## Withdraw the Release Candidates

Once the GA chart is staged, the release captain should withdraw the RCs of the same version from the staging catalog with the [Chart withdraw](https://github.com/rancher/charts/actions/workflows/chart-withdraw.yaml) workflow of `rancher/charts`.

Withdraw every RC of the version, one run each (`rc.1`, `rc.2`, ...). The workflow takes one exact version. It withdraws `longhorn` and `longhorn-crd` together, because they are one family.

## What Happens in rancher/charts

After the push, the workflow starts the `chart-staged` workflow of `rancher/charts` for the family `longhorn` and the version. 

1. It ships the two charts and builds the `index.yaml` entries.
2. It opens a pull request against the `staging` branch of `rancher/charts` from a branch in the same repository.
3. When its checks pass, the pull request is approved and squash-merged by the automation. Releases are merged one at a time.
4. If a check fails, the pull request stays open, and the run fails.

## Rules to Remember

- **Images must be mirrored first**
- **A pushed version is permanent**:
   Please test the release with a Release Candidate version first. Do not run the real step to "try it".
- **One run at a time**: 
   for the whole Longhorn family. A second run waits. GitHub keeps only one waiting run, so start the next after the first finishes.
- **Dry run first.**:
   It is the default.
- **The commit is a full SHA** on a release branch of `longhorn/charts`, and `app-version` must match its chart.
- **Give `version`**:
   When the version the `cargueiro` tool would pick is not the Longhorn convention (new Longhorn minor).

## Reference

- Cargueiro chart owner guide: <https://github.com/rancher/cargueiro/blob/main/docs/CHART_OWNER.md>
- Workflow: `.github/workflows/stage-charts.yaml` and `.github/workflows/scripts/prepare-charts.sh` in `longhorn/charts`
- Design and background: longhorn/longhorn#14487, rancher/ecm-distro-tools#1120
- Rancher Support Matrix : https://www.suse.com/suse-rancher/support-matrix/all-supported-versions/rancher-v2-15-4/

# Before Rancher v2.16

## Overview

This document describes the complete workflow for preparing and releasing a Longhorn chart into the Rancher Apps & Marketplace repository.

The Rancher Longhorn packaging consists of two charts:

* `longhorn`
* `longhorn-crd`

Both charts are derived from the upstream Longhorn Helm chart, but Rancher-specific patches, overlays, exclusions, RBAC rules, CRD validation, README changes, image versions, and metadata must be maintained separately.

The overall process is:

```text
Longhorn release artifacts ready
        |
        v
Mirror Longhorn images for Rancher
        |
        v
Prepare target rancher/charts branch
        |
        v
Create/update Longhorn package directories
        |
        v
Update package metadata
        |
        v
Rebase Rancher-specific patches
        |
        v
Update images
        |
        v
Update README patches
        |
        v
Refresh exclusions
        |
        v
Synchronize RBAC
        |
        v
Synchronize CRDs
        |
        v
Update release.yaml
        |
        v
make prepare
        |
        v
Review generated working charts
        |
        v
make patch
        |
        v
make charts
        |
        v
Validate generated assets
        |
        v
Commit and push
        |
        v
Open rancher/charts PR
        |
        v
QA install / upgrade / uninstall
        |
        v
Repeat/forward-port to all required Rancher branches
```

---

# 1. Define Release Variables

Before starting, define all release-specific values.

Example for Longhorn v1.12.1:

```bash
export LONGHORN_VERSION=1.12.1
export LONGHORN_TAG=v1.12.1
export LONGHORN_SERIES=1.12
export PREVIOUS_LONGHORN_SERIES=1.11

export RANCHER_BRANCH=dev-v2.15
export RANCHER_VERSION=2.15

export RELEASE_ISSUE=13505
```

The Rancher package version must be determined separately for every Rancher branch.

For example:

```bash
export RANCHER_PACKAGE_VERSION=109.4.0
```

Then:

```bash
export GENERATED_CHART_VERSION="${RANCHER_PACKAGE_VERSION}+up${LONGHORN_VERSION}"
```

Example:

```text
109.4.0+up1.12.1
```

> **Important:** Do not reuse the same Rancher package version across branches without verification.

For example, `dev-v2.12`, `dev-v2.14`, and `dev-v2.15` can use different Rancher package version prefixes.

Always inspect the existing Longhorn package in the target branch first.

Define commonly used paths:

```bash
export RANCHER_WORKDIR=~/assess/rancher/${RANCHER_BRANCH}
export RANCHER_CHARTS_DIR=${RANCHER_WORKDIR}/rancher_charts

export LONGHORN_CHARTS_DIR=~/assess/longhorn/longhorn_charts
export UPSTREAM_LONGHORN_CHART=${LONGHORN_CHARTS_DIR}/charts/longhorn

export MAIN_PACKAGE=${RANCHER_CHARTS_DIR}/packages/longhorn/longhorn/longhorn-${LONGHORN_SERIES}
export CRD_PACKAGE=${RANCHER_CHARTS_DIR}/packages/longhorn/longhorn-crd/longhorn-${LONGHORN_SERIES}
```

Before continuing:

```bash
echo "${LONGHORN_VERSION}"
echo "${RANCHER_BRANCH}"
echo "${RANCHER_PACKAGE_VERSION}"
echo "${GENERATED_CHART_VERSION}"
```

Make sure all values belong to the same release.

---

# 2. Mirror Longhorn Images for Rancher

Image mirroring should be prepared before or in parallel with the Rancher chart PR.

Use the Longhorn release image list as the source of truth:

```text
longhorn/longhorn@v${LONGHORN_VERSION}/deploy/longhorn-images.txt
```

For example:

```text
longhorn/longhorn@v1.12.1/deploy/longhorn-images.txt
```

Review every image and tag.

For example:

```bash
cat deploy/longhorn-images.txt
```

The list includes:

* Longhorn Manager
* Longhorn Engine
* Longhorn Instance Manager
* Longhorn Share Manager
* Backing Image Manager
* Longhorn UI
* Longhorn CLI
* CSI sidecars
* Support Bundle Kit
* Other release-specific images

Prepare the corresponding update in Rancher's artifact-mirroring repository.

Historically this task is often referred to as:

```text
rancher/image-mirrors
```

The repository is currently named:

```text
rancher/artifact-mirror
```

The image-mirror PR should reference the Longhorn release issue.

Before considering the mirror step complete:

* [ ] Every image from `deploy/longhorn-images.txt` is accounted for.
* [ ] Every image tag is correct.
* [ ] Newly introduced images are included.
* [ ] Removed images are reviewed.
* [ ] The mirror PR passes CI.
* [ ] Mirrored images can actually be pulled.

Do not rely only on the previous release image list.

---

# 3. Fork and Clone the Target rancher/charts Branch

Create a clean directory for each Rancher branch.

Example:

```bash
mkdir -p ~/assess/rancher/${RANCHER_BRANCH}
cd ~/assess/rancher/${RANCHER_BRANCH}
```

Clone your fork:

```bash
git clone https://github.com/<YOUR_GITHUB_ACCOUNT>/rancher_charts.git
cd rancher_charts
```

Add the official Rancher repository:

```bash
git remote add upstream https://github.com/rancher/charts.git
```

Verify:

```bash
git remote -v
```

Fetch current changes:

```bash
git fetch upstream
git fetch origin
```

Checkout the target development branch:

```bash
git checkout ${RANCHER_BRANCH}
```

Synchronize it with upstream:

```bash
git reset --hard upstream/${RANCHER_BRANCH}
```

Create a Longhorn release branch:

```bash
git checkout -b ${RANCHER_BRANCH}-lh-${LONGHORN_VERSION}
```

Example:

```text
dev-v2.15-lh-1.12.1
```

Verify:

```bash
git branch --show-current
```

---

# 4. Determine Whether a New Package Directory Is Required

Inspect existing packages:

```bash
find packages/longhorn/longhorn -maxdepth 2 -type d | sort
find packages/longhorn/longhorn-crd -maxdepth 2 -type d | sort
```

If the Longhorn minor-version directory already exists, modify it.

For example, for:

```text
1.12.0 -> 1.12.1
```

reuse:

```text
longhorn-1.12
```

Do not create another package directory.

If introducing a new minor version:

```text
1.11.x -> 1.12.x
```

copy the latest previous package.

Example:

```bash
cp -a \
  packages/longhorn/longhorn/longhorn-${PREVIOUS_LONGHORN_SERIES} \
  packages/longhorn/longhorn/longhorn-${LONGHORN_SERIES}
```

And:

```bash
cp -a \
  packages/longhorn/longhorn-crd/longhorn-${PREVIOUS_LONGHORN_SERIES} \
  packages/longhorn/longhorn-crd/longhorn-${LONGHORN_SERIES}
```

Example:

```bash
cp -a \
  packages/longhorn/longhorn/longhorn-1.11 \
  packages/longhorn/longhorn/longhorn-1.12

cp -a \
  packages/longhorn/longhorn-crd/longhorn-1.11 \
  packages/longhorn/longhorn-crd/longhorn-1.12
```

Use `cp -a` rather than `cp -rf` where possible so that permissions and directory structure are preserved.

---

# 5. Find Remaining Previous-Version Values

After copying the previous package, search for stale values.

For example:

```bash
grep -Rni "v1.11.3" \
  packages/longhorn/longhorn/longhorn-${LONGHORN_SERIES} \
  packages/longhorn/longhorn-crd/longhorn-${LONGHORN_SERIES}
```

Also search without the leading `v`:

```bash
grep -Rni "1.11.3" \
  packages/longhorn/longhorn/longhorn-${LONGHORN_SERIES} \
  packages/longhorn/longhorn-crd/longhorn-${LONGHORN_SERIES}
```

Search the old generated chart version if appropriate:

```bash
grep -Rni "<OLD_GENERATED_CHART_VERSION>" \
  packages/longhorn/longhorn/longhorn-${LONGHORN_SERIES} \
  packages/longhorn/longhorn-crd/longhorn-${LONGHORN_SERIES}
```

Do not blindly replace every result.

Review each occurrence and determine whether it represents:

* App version
* Image tag
* Chart version
* README content
* Historical documentation
* Patch context
* An intentionally preserved previous version

At the end of preparation, repeat these searches and confirm that no unintended old values remain.

---

# 6. Update package.yaml

Update both package files.

Main chart:

```text
packages/longhorn/longhorn/longhorn-${LONGHORN_SERIES}/package.yaml
```

CRD chart:

```text
packages/longhorn/longhorn-crd/longhorn-${LONGHORN_SERIES}/package.yaml
```

Both should reference the target Longhorn chart commit.

Example:

```yaml
url: https://github.com/longhorn/charts.git
subdirectory: charts/longhorn
commit: <LONGHORN_CHART_COMMIT>
version: <RANCHER_PACKAGE_VERSION>
doNotRelease: false
```

Example conceptually:

```yaml
url: https://github.com/longhorn/charts.git
subdirectory: charts/longhorn
commit: abcdef1234567890abcdef1234567890abcdef12
version: 109.4.0
doNotRelease: false
```

The generated chart version becomes:

```text
109.4.0+up1.12.1
```

The main and CRD packages should normally use the same:

```text
commit
version
```

Verify:

```bash
cat packages/longhorn/longhorn/longhorn-${LONGHORN_SERIES}/package.yaml

cat packages/longhorn/longhorn-crd/longhorn-${LONGHORN_SERIES}/package.yaml
```

---

# 7. Rebase Chart.yaml.patch

Review:

```text
generated-changes/patch/Chart.yaml.patch
```

for both:

```text
longhorn
longhorn-crd
```

Paths:

```bash
${MAIN_PACKAGE}/generated-changes/patch/Chart.yaml.patch
```

and:

```bash
${CRD_PACKAGE}/generated-changes/patch/Chart.yaml.patch
```

Search for the previous Longhorn version:

```bash
grep -n "1.11.3" \
  ${MAIN_PACKAGE}/generated-changes/patch/Chart.yaml.patch

grep -n "1.11.3" \
  ${CRD_PACKAGE}/generated-changes/patch/Chart.yaml.patch
```

Update version-specific patch content for the new release.

For example:

```text
v1.11.3 -> v1.12.1
```

or:

```text
v1.12.0 -> v1.12.1
```

Do not blindly modify the patch header/context if upstream `Chart.yaml` changed structurally.

If the patch no longer applies, regenerate it against the new upstream chart rather than forcing the old patch.

---

# 8. Update values.yaml.patch With New Image Tags

Review:

```text
${MAIN_PACKAGE}/generated-changes/patch/values.yaml.patch
```

Use the release image list as the authoritative source:

```text
longhorn/longhorn@v${LONGHORN_VERSION}/deploy/longhorn-images.txt
```

For example:

```text
v1.12.1/deploy/longhorn-images.txt
```

Update every corresponding image tag.

Typical images include:

```text
longhorn-manager
longhorn-engine
longhorn-instance-manager
longhorn-share-manager
backing-image-manager
longhorn-ui
longhorn-cli
csi-attacher
csi-provisioner
csi-resizer
csi-snapshotter
csi-node-driver-registrar
livenessprobe
support-bundle-kit
```

Check the patch:

```bash
grep -nE 'image:|tag:|repository:' \
  ${MAIN_PACKAGE}/generated-changes/patch/values.yaml.patch
```

Then compare with:

```bash
cat <path-to-longhorn-source>/deploy/longhorn-images.txt
```

> **Release gate:** Every image in the Rancher chart must match the target Longhorn release.

Do not assume that only the `longhornio/*:v${LONGHORN_VERSION}` tags changed. CSI sidecar versions can also change between releases.

---

# 9. Regenerate README.md.patch When Necessary

Check whether the package contains:

```bash
ls ${MAIN_PACKAGE}/generated-changes/patch/
```

If:

```text
README.md.patch
```

exists, it may need to be rebased for the new upstream README.

Set the previous generated Rancher chart version:

```bash
export PREVIOUS_GENERATED_CHART_VERSION=<previous-chart-version>
```

For example:

```text
109.3.2+up1.11.3
```

## 9.1 Main Longhorn README Patch

Copy the new upstream README:

```bash
cp \
  ${UPSTREAM_LONGHORN_CHART}/README.md \
  /tmp/README.md.org
```

Copy the existing Rancher-modified README from the previous chart:

```bash
cp \
  ${RANCHER_CHARTS_DIR}/charts/longhorn/${PREVIOUS_GENERATED_CHART_VERSION}/README.md \
  /tmp/README.md.mod
```

Generate the patch:

```bash
diff -Naur \
  /tmp/README.md.org \
  /tmp/README.md.mod \
  > /tmp/README.md.patch
```

Review:

```bash
less /tmp/README.md.patch
```

The patch header must match the Rancher chart-build working paths:

```diff
--- charts-original/README.md
+++ charts/README.md
```

Replace incorrect temporary paths in the generated diff.

Then:

```bash
cp \
  /tmp/README.md.patch \
  ${MAIN_PACKAGE}/generated-changes/patch/README.md.patch
```

## 9.2 longhorn-crd README Patch

Again use the upstream Longhorn README:

```bash
cp \
  ${UPSTREAM_LONGHORN_CHART}/README.md \
  /tmp/README.md.org
```

Use the previous Rancher CRD README:

```bash
cp \
  ${RANCHER_CHARTS_DIR}/charts/longhorn-crd/${PREVIOUS_GENERATED_CHART_VERSION}/README.md \
  /tmp/README.md.mod
```

Generate:

```bash
diff -Naur \
  /tmp/README.md.org \
  /tmp/README.md.mod \
  > /tmp/README.md-crd.patch
```

Correct the header:

```diff
--- charts-original/README.md
+++ charts/README.md
```

Copy:

```bash
cp \
  /tmp/README.md-crd.patch \
  ${CRD_PACKAGE}/generated-changes/patch/README.md.patch
```

Review both patches before continuing.

If the package did not previously use `README.md.patch`, do not add one automatically without understanding why.

---

# 10. Refresh CRD Package Exclusions

The `longhorn-crd` chart is generated from the same upstream Longhorn chart, but most non-CRD content must be excluded.

At minimum, refresh:

```text
questions.yaml
values.yaml
```

from the new upstream chart.

```bash
cp \
  ${UPSTREAM_LONGHORN_CHART}/questions.yaml \
  ${CRD_PACKAGE}/generated-changes/exclude/
```

```bash
cp \
  ${UPSTREAM_LONGHORN_CHART}/values.yaml \
  ${CRD_PACKAGE}/generated-changes/exclude/
```

Review all existing exclusions:

```bash
find \
  ${CRD_PACKAGE}/generated-changes/exclude \
  -type f \
  | sort
```

If upstream added a new template that must not be part of `longhorn-crd`, add it to the exclusion set.

Do not assume that the previous release's exclusions remain complete.

---

# 11. Refresh the Main Chart CRD Exclusion

This is a mandatory step.

The main Rancher `longhorn` chart does not install Longhorn CRDs directly. The CRDs are separated into the `longhorn-crd` chart.

Therefore refresh:

```text
${MAIN_PACKAGE}/generated-changes/exclude/templates/crds.yaml
```

from the target upstream Longhorn chart:

```bash
cp \
  ${UPSTREAM_LONGHORN_CHART}/templates/crds.yaml \
  ${MAIN_PACKAGE}/generated-changes/exclude/templates/crds.yaml
```

This guarantees that the excluded CRD manifest represents the target Longhorn release, not the previous release.

Review:

```bash
git diff -- \
  ${MAIN_PACKAGE}/generated-changes/exclude/templates/crds.yaml
```

Pay particular attention to:

* Newly introduced CRDs
* Removed CRDs
* New versions
* Schema changes

---

# 12. Synchronize userroles.yaml With clusterroles.yaml

Review the target upstream Longhorn chart:

```text
templates/clusterroles.yaml
```

and compare its Longhorn API resources with:

```text
${MAIN_PACKAGE}/generated-changes/overlay/templates/userroles.yaml
```

The Rancher overlay provides aggregate roles such as:

```text
longhorn-admin
longhorn-edit
longhorn-view
```

These roles explicitly list Longhorn resources.

Therefore, whenever Longhorn introduces a new CRD/resource, the Rancher aggregate roles must be reviewed.

Open the upstream resources:

```bash
grep -nE 'apiGroups:|resources:|verbs:' \
  ${UPSTREAM_LONGHORN_CHART}/templates/clusterroles.yaml
```

Review the Rancher overlay:

```bash
grep -nE 'apiGroups:|resources:|verbs:' \
  ${MAIN_PACKAGE}/generated-changes/overlay/templates/userroles.yaml
```

For newly introduced Longhorn resources, determine whether they need to be added to:

```text
longhorn-admin
longhorn-edit
longhorn-view
```

Include status subresources when appropriate:

```text
<resource>
<resource>/status
```

Example pattern:

```yaml
resources:
  - volumes
  - volumes/status
  - replicas
  - replicas/status
```

Do not blindly copy every upstream ClusterRole rule.

The goal is to keep Rancher's aggregate user roles aligned with the Longhorn resource model and intended permissions.

---

# 13. Synchronize validate-install-crd.yaml With crds.yaml

This is a **mandatory release gate** added to prevent the previous missing-CRD problem.

The source to review is:

```text
${MAIN_PACKAGE}/generated-changes/exclude/templates/crds.yaml
```

The validation overlay is:

```text
${MAIN_PACKAGE}/generated-changes/overlay/templates/validate-install-crd.yaml
```

`validate-install-crd.yaml` contains an explicit list similar to:

```yaml
# {{- set $found "longhorn.io/v1beta2/BackingImage" false -}}
# {{- set $found "longhorn.io/v1beta2/Backup" false -}}
# {{- set $found "longhorn.io/v1beta2/BackupTarget" false -}}
...
```

If a new CRD was introduced in the target Longhorn release, add the corresponding API kind.

For example, if a new CRD has:

```yaml
spec:
  group: longhorn.io
  names:
    kind: ExampleResource
```

then the validation overlay needs the appropriate entry, for example:

```yaml
# {{- set $found "longhorn.io/v1beta2/ExampleResource" false -}}
```

Use the actual API version defined by the release.

Do not copy the example literally.

## 13.1 Extract Expected CRD Kinds

Run:

```bash
CRDS_FILE=${MAIN_PACKAGE}/generated-changes/exclude/templates/crds.yaml

awk '
  /^  names:$/ {
    in_names=1
    next
  }

  in_names && /^    kind:/ {
    print $2
    in_names=0
  }
' "${CRDS_FILE}" \
  | sort -u \
  > /tmp/longhorn-expected-crds
```

Review:

```bash
cat /tmp/longhorn-expected-crds
```

## 13.2 Extract Validated CRD Kinds

```bash
VALIDATION_FILE=${MAIN_PACKAGE}/generated-changes/overlay/templates/validate-install-crd.yaml

grep -oE 'longhorn\.io/v1beta[0-9]+/[A-Za-z0-9]+' \
  "${VALIDATION_FILE}" \
  | awk -F/ '{print $3}' \
  | sort -u \
  > /tmp/longhorn-validated-crds
```

Review:

```bash
cat /tmp/longhorn-validated-crds
```

## 13.3 Find Missing CRDs

```bash
comm -23 \
  /tmp/longhorn-expected-crds \
  /tmp/longhorn-validated-crds
```

Expected output:

```text
<empty>
```

If a resource is displayed, it exists in `crds.yaml` but is missing from `validate-install-crd.yaml`.

Do not proceed until every newly introduced required CRD has been reviewed and added.

Also check unexpected validation entries:

```bash
comm -13 \
  /tmp/longhorn-expected-crds \
  /tmp/longhorn-validated-crds
```

A historical validation entry may sometimes be intentional for upgrade compatibility, so do not automatically delete entries from this output.

## 13.4 Mandatory CRD Review Rule

Whenever:

```text
templates/crds.yaml
```

changes upstream, always review:

```text
generated-changes/exclude/templates/crds.yaml
generated-changes/overlay/templates/validate-install-crd.yaml
generated-changes/overlay/templates/userroles.yaml
```

This should be treated as one logical release task.

---

# 14. Search Again for Stale Values

Before running `make prepare`, search the new packages again.

```bash
grep -Rni "v${PREVIOUS_LONGHORN_SERIES}" \
  ${MAIN_PACKAGE} \
  ${CRD_PACKAGE}
```

Use the actual previous full version as well:

```bash
grep -Rni "<PREVIOUS_LONGHORN_VERSION>" \
  ${MAIN_PACKAGE} \
  ${CRD_PACKAGE}
```

Review all matches.

At this point the package definitions should represent the target release.

---

# 15. Update release.yaml

Review the target branch's:

```text
release.yaml
```

Find the existing Longhorn entries.

```bash
grep -n "longhorn" release.yaml
```

Update or add the target generated versions according to the structure already used by the target Rancher branch.

Both charts must be considered:

```text
longhorn
longhorn-crd
```

Use:

```text
${GENERATED_CHART_VERSION}
```

Example:

```text
109.4.0+up1.12.1
```

Do not copy the `release.yaml` values from another Rancher branch without checking its version prefix.

Review:

```bash
git diff -- release.yaml
```

---

# 16. Prepare the Main and CRD Charts

Run `prepare` for both packages.

Main:

```bash
export CHARTS_ACTION=prepare

PACKAGE=longhorn/longhorn/longhorn-${LONGHORN_SERIES}/ \
  make ${CHARTS_ACTION}
```

CRD:

```bash
PACKAGE=longhorn/longhorn-crd/longhorn-${LONGHORN_SERIES}/ \
  make ${CHARTS_ACTION}
```

Or together:

```bash
export CHARTS_ACTION=prepare

PACKAGE=longhorn/longhorn/longhorn-${LONGHORN_SERIES}/ \
  make ${CHARTS_ACTION} && \
PACKAGE=longhorn/longhorn-crd/longhorn-${LONGHORN_SERIES}/ \
  make ${CHARTS_ACTION}
```

`make prepare` creates the working charts by applying:

* Upstream chart
* Exclusions
* Patches
* Overlays

If `make prepare` fails, do not immediately modify generated output.

Identify which patch/exclusion/overlay no longer applies to the new upstream chart.

---

# 17. Review the Prepared Working Charts

After `make prepare`, inspect the generated working directories.

For the main package:

```bash
find \
  packages/longhorn/longhorn/longhorn-${LONGHORN_SERIES}/charts \
  -maxdepth 2 \
  -type f \
  | sort
```

For the CRD package:

```bash
find \
  packages/longhorn/longhorn-crd/longhorn-${LONGHORN_SERIES}/charts \
  -maxdepth 2 \
  -type f \
  | sort
```

Verify the main chart:

```bash
grep -E '^version:|^appVersion:' \
  packages/longhorn/longhorn/longhorn-${LONGHORN_SERIES}/charts/Chart.yaml
```

Verify CRD chart metadata:

```bash
grep -E '^name:|^version:|^appVersion:' \
  packages/longhorn/longhorn-crd/longhorn-${LONGHORN_SERIES}/charts/Chart.yaml
```

Verify image values:

```bash
grep -RniE 'repository:|tag:' \
  packages/longhorn/longhorn/longhorn-${LONGHORN_SERIES}/charts/values.yaml
```

Compare them again with `longhorn-images.txt`.

---

# 18. Verify CRD Separation After prepare

The main chart must not independently install the CRDs delegated to `longhorn-crd`.

Check the main working chart:

```bash
find \
  packages/longhorn/longhorn/longhorn-${LONGHORN_SERIES}/charts/templates \
  -name 'crds.yaml' \
  -print
```

Review the CRD working chart:

```bash
find \
  packages/longhorn/longhorn-crd/longhorn-${LONGHORN_SERIES}/charts/templates \
  -type f \
  | sort
```

Render it:

```bash
helm template longhorn-crd \
  packages/longhorn/longhorn-crd/longhorn-${LONGHORN_SERIES}/charts \
  --namespace longhorn-system \
  > /tmp/longhorn-crd-rendered.yaml
```

List rendered CRDs:

```bash
grep -A6 '^kind: CustomResourceDefinition$' \
  /tmp/longhorn-crd-rendered.yaml \
  | grep 'name: .*\.longhorn\.io'
```

A newly introduced CRD must be present here.

---

# 19. Review Rancher User Roles After prepare

Render the main chart:

```bash
helm template longhorn \
  packages/longhorn/longhorn/longhorn-${LONGHORN_SERIES}/charts \
  --namespace longhorn-system \
  > /tmp/longhorn-rendered.yaml
```

Review the aggregate roles:

```bash
grep -n -A40 'name: "longhorn-admin"' \
  /tmp/longhorn-rendered.yaml

grep -n -A40 'name: "longhorn-edit"' \
  /tmp/longhorn-rendered.yaml

grep -n -A40 'name: "longhorn-view"' \
  /tmp/longhorn-rendered.yaml
```

Confirm new Longhorn resources are included where required.

---

# 20. Review Git State Before Patch

Run:

```bash
git status
```

Then:

```bash
git diff
```

Review specifically:

```bash
git diff -- packages/longhorn
```

At this stage, manually created or modified `generated-changes` should be visible.

---

# 21. Commit the Preparation Baseline

Stage the package directories:

```bash
git add \
  packages/longhorn/longhorn/longhorn-${LONGHORN_SERIES}/ \
  packages/longhorn/longhorn-crd/longhorn-${LONGHORN_SERIES}/
```

If `release.yaml` was intentionally updated at this stage:

```bash
git add release.yaml
```

Review:

```bash
git diff --cached
```

Commit:

```bash
git commit -s
```

Recommended commit message:

```text
make prepare/patch

release Longhorn v1.12.1 into Rancher 2.15

Longhorn #13505
```

> `make prepare/patch` above is the **commit subject**, not a Make command.

Do not run:

```text
make prepare/patch
```

as a shell command unless the repository explicitly provides such a target.

---

# 22. Generate/Refresh Patches

Now run the patch operation for both packages.

```bash
export CHARTS_ACTION=patch
```

Main:

```bash
PACKAGE=longhorn/longhorn/longhorn-${LONGHORN_SERIES}/ \
  make ${CHARTS_ACTION}
```

CRD:

```bash
PACKAGE=longhorn/longhorn-crd/longhorn-${LONGHORN_SERIES}/ \
  make ${CHARTS_ACTION}
```

Together:

```bash
export CHARTS_ACTION=patch

PACKAGE=longhorn/longhorn/longhorn-${LONGHORN_SERIES}/ \
  make ${CHARTS_ACTION} && \
PACKAGE=longhorn/longhorn-crd/longhorn-${LONGHORN_SERIES}/ \
  make ${CHARTS_ACTION}
```

Review what changed:

```bash
git status
git diff -- packages/longhorn
```

Pay special attention to:

```text
Chart.yaml.patch
values.yaml.patch
README.md.patch
exclude/templates/crds.yaml
overlay/templates/userroles.yaml
overlay/templates/validate-install-crd.yaml
```

Amend the preparation commit:

```bash
git add packages/longhorn
git commit --amend -s --no-edit --date="$(date -R)"
```

If other intended tracked files changed:

```bash
git add <files>
git commit --amend -s --no-edit --date="$(date -R)"
```

---

# 23. Clean and Re-prepare as a Reproducibility Test

After patch generation, it is useful to make sure that the package can be reconstructed cleanly.

Run the package clean operation according to the repository workflow.

Then run `prepare` again:

```bash
PACKAGE=longhorn/longhorn/longhorn-${LONGHORN_SERIES}/ \
  make prepare

PACKAGE=longhorn/longhorn-crd/longhorn-${LONGHORN_SERIES}/ \
  make prepare
```

If the second `make prepare` succeeds and produces the intended chart, the `generated-changes` are reproducible.

> Never run `make clean` before saving working-chart changes with `make patch`.

---

# 24. Generate the Final Rancher Charts

Run the chart generation action.

```bash
export CHARTS_ACTION=charts
```

Main:

```bash
PACKAGE=longhorn/longhorn/longhorn-${LONGHORN_SERIES}/ \
  make ${CHARTS_ACTION}
```

CRD:

```bash
PACKAGE=longhorn/longhorn-crd/longhorn-${LONGHORN_SERIES}/ \
  make ${CHARTS_ACTION}
```

Together:

```bash
export CHARTS_ACTION=charts

PACKAGE=longhorn/longhorn/longhorn-${LONGHORN_SERIES}/ \
  make ${CHARTS_ACTION} && \
PACKAGE=longhorn/longhorn-crd/longhorn-${LONGHORN_SERIES}/ \
  make ${CHARTS_ACTION}
```

This should generate artifacts similar to:

```text
assets/longhorn/longhorn-${GENERATED_CHART_VERSION}.tgz

assets/longhorn-crd/longhorn-crd-${GENERATED_CHART_VERSION}.tgz

charts/longhorn/${GENERATED_CHART_VERSION}/

charts/longhorn-crd/${GENERATED_CHART_VERSION}/
```

For example:

```text
assets/longhorn/longhorn-109.4.0+up1.12.1.tgz

assets/longhorn-crd/longhorn-crd-109.4.0+up1.12.1.tgz

charts/longhorn/109.4.0+up1.12.1/

charts/longhorn-crd/109.4.0+up1.12.1/
```

Other generated metadata may also change, such as:

```text
index.yaml
release.yaml
```

depending on the branch/build process.

---

# 25. Validate the Generated Chart Contents

Check:

```bash
git status
git diff --stat
```

Inspect main generated metadata:

```bash
cat \
  charts/longhorn/${GENERATED_CHART_VERSION}/Chart.yaml
```

Inspect CRD generated metadata:

```bash
cat \
  charts/longhorn-crd/${GENERATED_CHART_VERSION}/Chart.yaml
```

Verify:

```text
appVersion: v1.12.1
version: 109.4.0+up1.12.1
```

or the appropriate target values.

---

# 26. Verify Images in the Generated Chart

Search generated values:

```bash
grep -RniE 'repository:|tag:' \
  charts/longhorn/${GENERATED_CHART_VERSION}/values.yaml
```

Compare with:

```text
deploy/longhorn-images.txt
```

The image validation should happen twice:

1. Before `make charts` in `values.yaml.patch`.
2. After `make charts` in the actual generated chart.

This prevents a patch error from silently producing incorrect final image tags.

---

# 27. Verify Generated CRDs

Render the final CRD chart:

```bash
helm template longhorn-crd \
  charts/longhorn-crd/${GENERATED_CHART_VERSION} \
  --namespace longhorn-system \
  > /tmp/final-longhorn-crd.yaml
```

List all CRDs:

```bash
grep -A6 '^kind: CustomResourceDefinition$' \
  /tmp/final-longhorn-crd.yaml \
  | grep 'name: .*\.longhorn\.io'
```

Make sure newly introduced CRDs are present.

If a new CRD was added for this Longhorn release, explicitly verify it:

```bash
grep '<NEW_CRD_NAME>.longhorn.io' \
  /tmp/final-longhorn-crd.yaml
```

---

# 28. Verify validate-install-crd.yaml in Final Chart

Check:

```bash
grep -n 'longhorn.io/' \
  charts/longhorn/${GENERATED_CHART_VERSION}/templates/validate-install-crd.yaml
```

Confirm every newly introduced CRD kind is represented.

This validation must be done on the **final generated chart**, not only on `generated-changes`.

---

# 29. Verify userroles.yaml in Final Chart

Check:

```bash
grep -n -A40 'name: "longhorn-admin"' \
  charts/longhorn/${GENERATED_CHART_VERSION}/templates/userroles.yaml
```

Also verify:

```text
longhorn-edit
longhorn-view
```

Make sure newly introduced Longhorn resources are present where appropriate.

---

# 30. Run Helm Lint and Render Checks

Run:

```bash
helm lint \
  charts/longhorn/${GENERATED_CHART_VERSION}
```

Run:

```bash
helm lint \
  charts/longhorn-crd/${GENERATED_CHART_VERSION}
```

Render both:

```bash
helm template longhorn \
  charts/longhorn/${GENERATED_CHART_VERSION} \
  --namespace longhorn-system \
  > /tmp/final-longhorn.yaml
```

```bash
helm template longhorn-crd \
  charts/longhorn-crd/${GENERATED_CHART_VERSION} \
  --namespace longhorn-system \
  > /tmp/final-longhorn-crd.yaml
```

Investigate rendering errors before creating the PR.

---

# 31. Run Repository Validation

Run:

```bash
make validate
```

If validation changes or requests changes to:

```text
release.yaml
index.yaml
```

review those changes rather than blindly committing them.

Then rerun:

```bash
make validate
```

until validation succeeds.

---

# 32. Commit the Generated Charts

Stage only the intended generated output.

For example:

```bash
git add \
  assets/longhorn/longhorn-${GENERATED_CHART_VERSION}.tgz \
  assets/longhorn-crd/longhorn-crd-${GENERATED_CHART_VERSION}.tgz \
  charts/longhorn/${GENERATED_CHART_VERSION}/ \
  charts/longhorn-crd/${GENERATED_CHART_VERSION}/
```

Also stage expected generated metadata:

```bash
git add index.yaml
```

And, if changed intentionally:

```bash
git add release.yaml
```

Review:

```bash
git diff --cached --stat
git diff --cached
```

Then:

```bash
git commit -s
```

Recommended commit message:

```text
make charts

release Longhorn v1.12.1 into Rancher 2.15

Longhorn #13505
```

> `make charts` here is also the recommended **commit subject** after the actual chart-generation command has already been run.

A clean PR generally contains two logical commits:

```text
1. make prepare/patch
2. make charts
```

---

# 33. Final Stale-Version Check

Before pushing:

```bash
grep -Rni "<PREVIOUS_LONGHORN_VERSION>" \
  packages/longhorn/longhorn/longhorn-${LONGHORN_SERIES} \
  packages/longhorn/longhorn-crd/longhorn-${LONGHORN_SERIES}
```

Also check the generated output:

```bash
grep -Rni "<PREVIOUS_LONGHORN_VERSION>" \
  charts/longhorn/${GENERATED_CHART_VERSION} \
  charts/longhorn-crd/${GENERATED_CHART_VERSION}
```

Review every remaining occurrence.

---

# 34. Final Diff Review

Run:

```bash
git status
```

Expected:

```text
working tree clean
```

Review commits:

```bash
git log --oneline -5
```

Expected structure:

```text
<sha> make charts
<sha> make prepare/patch
```

Compare against upstream:

```bash
git diff \
  upstream/${RANCHER_BRANCH}...HEAD \
  --stat
```

Then:

```bash
git diff \
  upstream/${RANCHER_BRANCH}...HEAD
```

Verify no unrelated charts or packages changed.

---

# 35. Push the Branch

Push:

```bash
git push -u origin \
  ${RANCHER_BRANCH}-lh-${LONGHORN_VERSION}
```

Example:

```bash
git push -u origin dev-v2.15-lh-1.12.1
```

---

# 36. Create the rancher/charts Pull Request

Create the PR against:

```text
rancher/charts:${RANCHER_BRANCH}
```

Recommended title:

```text
[dev-v2.15] longhorn 109.4.0+up1.12.1 add
```

Use the actual target branch and generated chart version.

Example PR description:

```markdown
Release Longhorn v1.12.1 into Rancher 2.15.

Longhorn:
longhorn/longhorn#13505

Image mirror:
rancher/artifact-mirror#<PR_NUMBER>

### Validation

- [x] Longhorn and Longhorn CRD package metadata updated
- [x] Image versions verified against `deploy/longhorn-images.txt`
- [x] `README.md.patch` reviewed
- [x] CRD chart exclusions reviewed
- [x] `userroles.yaml` reviewed against upstream `clusterroles.yaml`
- [x] `validate-install-crd.yaml` reviewed against target `crds.yaml`
- [x] Newly introduced CRDs included
- [x] Final CRD chart rendered successfully
- [x] Helm lint passed
- [x] `make validate` passed

New CRDs introduced in this Longhorn release:

- <CRD>, or
- None

Longhorn release issue:
#13505
```

Add appropriate Rancher and Longhorn reviewers according to the current ownership/review process.

Do not hard-code reviewer names into the permanent Wiki because ownership can change.

---

# 37. QA: Fresh Installation

QA must verify the generated Rancher chart can be installed successfully.

After installation:

```bash
helm list -n longhorn-system
```

Expected releases include:

```text
longhorn-crd
longhorn
```

Check pods:

```bash
kubectl -n longhorn-system get pods
```

Check Longhorn CRDs:

```bash
kubectl get crd \
  -o name \
  | grep 'longhorn.io' \
  | sort
```

Check Longhorn nodes:

```bash
kubectl -n longhorn-system get nodes.longhorn.io
```

Check Longhorn volumes:

```bash
kubectl -n longhorn-system get volumes.longhorn.io
```

Check Longhorn settings:

```bash
kubectl -n longhorn-system get settings.longhorn.io
```

---

# 38. QA: Explicit New-CRD Test

When the release introduces a new CRD, do not rely only on `kubectl get crd | grep longhorn`.

Verify the specific new CRD:

```bash
kubectl get crd <new-crd-name>.longhorn.io
```

Also verify that its API is discoverable:

```bash
kubectl api-resources \
  --api-group=longhorn.io
```

This test specifically protects against a repeat of the missing-CRD packaging issue.

---

# 39. QA: Functional Volume Test

Create a Longhorn-backed PVC and workload.

Verify:

* PVC becomes Bound.
* Volume attaches.
* Pod mounts the volume.
* Data can be written.
* Data can be read.
* Pod restart preserves data.
* Volume detach/attach works.
* New volume creation works.

Useful checks:

```bash
kubectl get pvc
kubectl get pv
```

```bash
kubectl -n longhorn-system get volumes.longhorn.io
```

```bash
kubectl -n longhorn-system get replicas.longhorn.io
```

---

# 40. QA: Upgrade Test

Install the previous supported Rancher Longhorn chart.

Record CRDs before upgrade:

```bash
kubectl get crd \
  -o name \
  | grep 'longhorn.io' \
  | sort \
  > /tmp/crds-before
```

Create test volumes and write data.

Upgrade to:

```text
${GENERATED_CHART_VERSION}
```

Record CRDs after upgrade:

```bash
kubectl get crd \
  -o name \
  | grep 'longhorn.io' \
  | sort \
  > /tmp/crds-after
```

Compare:

```bash
diff -u \
  /tmp/crds-before \
  /tmp/crds-after
```

For new CRDs, confirm they appear after the upgrade.

Verify:

```bash
kubectl -n longhorn-system get pods
```

```bash
kubectl -n longhorn-system get volumes.longhorn.io
```

Confirm:

* Existing volumes remain healthy.
* Existing data is intact.
* Workloads continue functioning.
* New volumes can be created.
* New CRDs exist.
* No unexpected upgrade jobs remain.
* No components are stuck or crash-looping.

For a patch release, test upgrade from the previous patch release where applicable.

Also test the supported upgrade path from the last patch of the previous feature/minor release when required by the Longhorn release plan.

---

# 41. QA: Uninstallation

Verify Longhorn can be uninstalled through the supported Rancher workflow.

Check:

```bash
helm list -n longhorn-system
```

And:

```bash
kubectl -n longhorn-system get pods
```

Validate CRD behavior according to the supported Longhorn uninstall procedure.

Do not manually remove resources just to make the test pass unless that action is part of the documented uninstall workflow.

---

# 42. Verify Final Running Images

After installation:

```bash
kubectl -n longhorn-system get pods \
  -o jsonpath='{..image}' \
  | tr -s '[[:space:]]' '\n' \
  | sort -u
```

Compare this list with:

```text
deploy/longhorn-images.txt
```

This verifies that:

1. `values.yaml.patch` was correct.
2. Generated Rancher values were correct.
3. Rancher deployed the intended images.
4. Image mirroring covered the actual running images.

---

# 43. Record QA Results in the PR

Example:

```markdown
### QA Validation

Rancher:
v2.15.x

Longhorn:
109.4.0+up1.12.1

- [x] Fresh installation
- [x] Longhorn CRD chart installation
- [x] All expected CRDs present
- [x] Newly introduced CRDs present
- [x] Volume create/attach/read/write
- [x] Upgrade
- [x] Existing data preserved
- [x] New volume after upgrade
- [x] Uninstallation

Upgrade tested:

<OLD_VERSION>
->
109.4.0+up1.12.1
```

---

# 44. Repeat for Every Applicable Active Rancher Branch

Do not stop after preparing only one Rancher branch.

Determine all Rancher versions that should receive the Longhorn release.

For each branch:

```text
dev-v2.x
```

repeat the process.

The following values are branch-specific:

```text
RANCHER_BRANCH
RANCHER_VERSION
RANCHER_PACKAGE_VERSION
GENERATED_CHART_VERSION
PREVIOUS_GENERATED_CHART_VERSION
```

The following normally remain the same:

```text
LONGHORN_VERSION
LONGHORN_TAG
LONGHORN_SERIES
LONGHORN_CHART_COMMIT
RELEASE_ISSUE
Longhorn image versions
Longhorn CRD set
```

Use forward-porting where the Rancher Charts process supports it, but review the resulting chart independently on every branch.

A successful PR in one branch does not guarantee that another branch's package version or generated chart metadata is correct.

---

# 45. Release Completion Criteria

The Longhorn Rancher Chart task is complete only after all required pieces are done.

## Image Mirror

* [ ] All target Longhorn images reviewed.
* [ ] New images added.
* [ ] Correct tags used.
* [ ] Mirror PR merged.
* [ ] Mirrored images pull successfully.

## Package Preparation

* [ ] Correct Rancher branch.
* [ ] Correct package directory.
* [ ] Correct upstream Longhorn chart commit.
* [ ] Correct branch-specific Rancher package version.
* [ ] No unintended stale old-version values.

## Images

* [ ] `values.yaml.patch` matches `longhorn-images.txt`.
* [ ] Generated `values.yaml` matches `longhorn-images.txt`.
* [ ] Deployed images match the expected release.

## README

* [ ] `README.md.patch` reviewed/rebased where present.
* [ ] Main README is correct.
* [ ] CRD README is correct.

## CRD Package Exclusions

* [ ] `questions.yaml` refreshed.
* [ ] `values.yaml` refreshed.
* [ ] Other exclusions reviewed against new upstream templates.

## CRDs

* [ ] Main chart `exclude/templates/crds.yaml` refreshed.
* [ ] New CRDs identified.
* [ ] Removed CRDs reviewed.
* [ ] `validate-install-crd.yaml` synchronized.
* [ ] No new CRD is missing from validation.
* [ ] Final `longhorn-crd` chart contains every expected CRD.

## RBAC

* [ ] Upstream `clusterroles.yaml` reviewed.
* [ ] `userroles.yaml` updated where required.
* [ ] `longhorn-admin` reviewed.
* [ ] `longhorn-edit` reviewed.
* [ ] `longhorn-view` reviewed.

## Generation

* [ ] `make prepare` passes.
* [ ] Working charts manually reviewed.
* [ ] `make patch` passes.
* [ ] Clean/re-prepare is reproducible.
* [ ] `make charts` passes.
* [ ] Helm lint passes.
* [ ] Helm rendering passes.
* [ ] `make validate` passes.

## Git

* [ ] Only expected package files changed.
* [ ] Only expected generated charts changed.
* [ ] No unrelated chart changes.
* [ ] `make prepare/patch` commit exists.
* [ ] `make charts` commit exists.
* [ ] Working tree is clean.

## QA

* [ ] Fresh installation passes.
* [ ] CRD chart installs correctly.
* [ ] Main chart installs correctly.
* [ ] All CRDs exist.
* [ ] New CRDs explicitly verified.
* [ ] Volume functional test passes.
* [ ] Upgrade passes.
* [ ] Existing data survives upgrade.
* [ ] New volume works after upgrade.
* [ ] Uninstallation passes.

## Branch Coverage

* [ ] All required active Rancher branches identified.
* [ ] PR created for every required branch or forward-port completed.
* [ ] Correct package version used for each branch.
* [ ] Required PRs merged.

---

# 46. Common Problems

## Problem: `make prepare` Fails

Cause:

An existing patch no longer applies to the new upstream chart.

Action:

1. Identify the failing patch.
2. Compare old and new upstream files.
3. Understand the Rancher-specific customization.
4. Reapply it to the new working chart.
5. Regenerate the patch with `make patch`.

Do not force an old patch to apply without understanding the intended change.

---

## Problem: Newly Introduced CRD Is Missing

Check:

```text
generated-changes/exclude/templates/crds.yaml
```

Then:

```text
generated-changes/overlay/templates/validate-install-crd.yaml
```

Then render:

```text
longhorn-crd
```

Required relationship:

```text
Target upstream crds.yaml
        |
        v
Main chart exclude/templates/crds.yaml
        |
        +------> validate-install-crd.yaml
        |
        +------> generated longhorn-crd chart
```

A new CRD must be accounted for in all appropriate locations.

---

## Problem: New CRD Exists but Rancher Users Cannot Access It

Check:

```text
generated-changes/overlay/templates/userroles.yaml
```

Compare against:

```text
upstream templates/clusterroles.yaml
```

A newly introduced CRD may also require updating Rancher's aggregate:

```text
longhorn-admin
longhorn-edit
longhorn-view
```

roles.

---

## Problem: Wrong Longhorn Image Is Used

Compare all three:

```text
deploy/longhorn-images.txt

generated-changes/patch/values.yaml.patch

charts/longhorn/<version>/values.yaml
```

Then compare with live images:

```bash
kubectl -n longhorn-system get pods \
  -o jsonpath='{..image}' \
  | tr -s '[[:space:]]' '\n' \
  | sort -u
```

---

## Problem: Wrong Rancher Chart Version

Check:

```text
package.yaml
```

Remember:

```text
package.yaml:
version: <RANCHER_PACKAGE_VERSION>
```

Generated:

```text
<RANCHER_PACKAGE_VERSION>+up<LONGHORN_VERSION>
```

Do not copy a package version from another Rancher branch.

---

## Problem: README Patch Does Not Apply

Regenerate it using:

```text
new upstream README
        vs
previous Rancher-customized README
```

Then correct the patch headers to:

```diff
--- charts-original/README.md
+++ charts/README.md
```

---

## Problem: `make clean` Deleted Working Changes

Correct sequence:

```text
make prepare
     |
     v
modify working chart
     |
     v
make patch
     |
     v
make clean
```

Never clean unsaved working-chart modifications.

---

# 47. Recommended Release Sequence Summary

For a normal release, use this sequence:

```bash
# 1. Set variables.
export LONGHORN_VERSION=1.12.1
export LONGHORN_SERIES=1.12
export RANCHER_BRANCH=dev-v2.15

# 2. Clone/sync rancher/charts and create branch.

# 3. Create/reuse package directories.

# 4. Update package.yaml.

# 5. Update Chart.yaml.patch.

# 6. Update values.yaml.patch from longhorn-images.txt.

# 7. Rebase README.md.patch.

# 8. Refresh CRD package exclusions.

# 9. Refresh main exclude/templates/crds.yaml.

# 10. Synchronize userroles.yaml.

# 11. Synchronize validate-install-crd.yaml.

# 12. Update release.yaml.

# 13. Search for stale old versions.

# 14. Prepare.
PACKAGE=longhorn/longhorn/longhorn-${LONGHORN_SERIES}/ make prepare

PACKAGE=longhorn/longhorn-crd/longhorn-${LONGHORN_SERIES}/ make prepare

# 15. Review working charts.

# 16. Commit preparation baseline.
git add packages/longhorn release.yaml
git commit -s
# Subject: make prepare/patch

# 17. Patch.
PACKAGE=longhorn/longhorn/longhorn-${LONGHORN_SERIES}/ make patch

PACKAGE=longhorn/longhorn-crd/longhorn-${LONGHORN_SERIES}/ make patch

# 18. Amend preparation commit.
git add packages/longhorn
git commit --amend -s --no-edit --date="$(date -R)"

# 19. Re-prepare/review if necessary.

# 20. Generate charts.
PACKAGE=longhorn/longhorn/longhorn-${LONGHORN_SERIES}/ make charts

PACKAGE=longhorn/longhorn-crd/longhorn-${LONGHORN_SERIES}/ make charts

# 21. Validate.
make validate

# 22. Review generated charts and CRDs.

# 23. Commit generated assets.
git add assets/longhorn assets/longhorn-crd
git add charts/longhorn charts/longhorn-crd
git add index.yaml release.yaml

git commit -s
# Subject: make charts

# 24. Final review.
git status
git diff upstream/${RANCHER_BRANCH}...HEAD --stat

# 25. Push.
git push -u origin ${RANCHER_BRANCH}-lh-${LONGHORN_VERSION}
```

---

# 48. Key Rules to Remember

### Rule 1 — Images

Always derive target image versions from:

```text
deploy/longhorn-images.txt
```

Never only replace `v1.x.y` tags by search-and-replace.

### Rule 2 — Rancher Versioning

The Rancher package version is branch-specific.

Never copy a `109.x` package version into another Rancher branch without verifying that branch's versioning.

### Rule 3 — CRDs

Whenever upstream:

```text
templates/crds.yaml
```

changes, review all three:

```text
generated-changes/exclude/templates/crds.yaml

generated-changes/overlay/templates/validate-install-crd.yaml

generated-changes/overlay/templates/userroles.yaml
```

### Rule 4 — RBAC

A new Longhorn CRD can also mean a new Rancher RBAC resource.

Always compare:

```text
upstream templates/clusterroles.yaml
```

with:

```text
overlay/templates/userroles.yaml
```

### Rule 5 — Generated Output

Do not trust package preparation alone.

Always verify the final:

```text
charts/longhorn/<version>/
charts/longhorn-crd/<version>/
```

### Rule 6 — Reproducibility

The package should be reproducible from:

```text
upstream chart
+
generated-changes
```

A clean `make prepare` should reconstruct the intended Rancher chart.

### Rule 7 — QA

A successful Helm render is not enough.

At minimum verify:

```text
fresh install
CRDs
volume operation
upgrade
uninstall
running images
```

### Rule 8 — Active Branches

Preparing one Rancher branch does not complete the Longhorn Rancher Chart release.

Repeat or forward-port the release to every applicable active Rancher branch.
