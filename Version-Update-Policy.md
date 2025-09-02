# Kubernetes Version Update
* Do not raise the minimum version of Kubernetes until our new features rely on a specific minimum K8s version. This is an example of how to select a new min K8s version when we have to bump it https://github.com/longhorn/longhorn/issues/3891#issuecomment-1131258472
* Continue mentioning the minimum version as usual (it's 1.21 now) but only test the actively supported K8s versions (1.26, 1.27, 1.28 now).
* Test the latest supported Kubernetes version (minor, ex: 1.31). However, all actively supported versions (minor, ex: 1.31, 1.30, 1.29) will be mentioned in the [documented](https://longhorn.io/docs/1.7.2/best-practices/#kubernetes-version) for the recommended versions, but it doesn’t mean they are the only supported versions. Longhorn supports all versions equal to or after minimum version (1.21 now).
  > Here's an example: <br>
  > Longhorn's supported versions are v1.6, v1.7 and v1.8. <br>
  > Kubernetes' supported versions v1.29, v1.30 and v1.31 (https://endoflife.date/kubernetes)

Then, we will test the next Longhorn feature and patch releases on Kubernetes v1.31 and set the recommended Kubernetes to v1.31, v1.30 and v1.29.
* This can provide QA with a clear idea of what they should test. Align with the upstream.
* Update documentation with all versions we support, but highlight the versions that will be verified in each release as an OS distribution.

# Kubernetes Dependent Library Version Update
* Continue updating the versions for new feature releases.
* Update the versions of maintained releases as needed, particularly for CVE resolution.
* Update Kubernetes client libraries independently of the minimum version. It was assumed to be backward-compatible.

# Golang Version Update
* Continue updating the versions for new feature releases.
* Update the versions of maintained releases as needed, especially for CVE resolution.

# Library Depednecy Update in Shared Libraries.
* Ensure that all shared libraries remain compatible with all actively supported releases, particularly Kubernetes libraries.
  * For example, go-common-libs should use library versions (ex: kube-api) compatible with those used in the 1.6.x components if the actively supported branches are 1.7.x and 1.6.x, as 1.6.x is the oldest supported branch.
* Once the oldest supported branch reaches EOL, it is acceptable to update dependencies that may introduce incompatibilities.

# CSI Sidecar Version Update
* Continue updating the versions for new feature releases.
* Update the versions of maintained releases as needed, especially for CVE resolution.

# OS Distro Version Update for each feature/patch release

| Priority     | OS Distros                  | LTS Versions to Validate | Feature Release Test Scope                                                                 | Patch Release Test Scope   |
|--------------|-----------------------------|---------------------------|--------------------------------------------------------------------------------------|--------------------|
| **Must**     | SLES, SLE Micro, RHEL, Ubuntu | 2 LTS Minor Releases      | - **Latest LTS** (e.g. SLES 15 SP7, Ubuntu 24.04): **Full Regression**<br>- **Older LTS** (e.g. SLES 15 SP6, Ubuntu 22.04): **Core Testing** | Both **Latest LTS** and **Older LTS**: **Core Testing** |
| **Recommended** (if resources available) | Talos                       | 1 LTS (Latest only)       | - **Latest LTS**: **Core Testing**                                                    | **Latest LTS**: **Core Testing** |
| **Optional** (if resources available)    | Rocky, Oracle, …            | 1 LTS (Latest only)       | - **Latest LTS**: **Core Testing**                                                    | **Latest LTS**: **Core Testing** |