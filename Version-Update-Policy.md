# Kubernetes Version Update
* Do not raise the minimum version of Kubernetes until our new features rely on a specific minimum K8s version. This is an example of how to select a new min K8s version when we have to bump it https://github.com/longhorn/longhorn/issues/3891#issuecomment-1131258472
* Continue mentioning the minimum version as usual (it's 1.21 now) but only test the actively supported K8s versions (1.26, 1.27, 1.28 now).
* Test the latest supported Kubernetes version (minor, ex: 1.31). However, all actively supported versions (minor, ex: 1.31, 1.30, 1.29) will be mentioned in the [documented](https://longhorn.io/docs/1.7.2/best-practices/#kubernetes-version) for the recommended versions, but it doesn’t mean they are the only supported versions. Longhorn supports all versions equal to or after minimum version (1.21 now).
  > Here's an example: <br>
  > Longhorn's supported versions are v1.8, v1.9 and v1.10. <br>
  > Kubernetes' supported versions v1.22, v1.33 and v1.34 (https://endoflife.date/kubernetes)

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

# OS Distro Version Update for Each Feature/Patch Release

| Priority              | OS Distros       | Community Feature Release Test Scope                | Community Patch Release Test Scope |
|-----------------------|------------------|-----------------------------------------------------|------------------------------------|
| Must                  | SLES, SLES Micro, RHEL, Ubuntu | - Latest LTS (e.g. SLES 16-0, Ubuntu 24.04, RHEL 10.1): Full Regression<br>- Older LTS (e.g. SLES 15SP7, Ubuntu 22.04, RHEL 10.0): Core Testing | Only validate SLES<br>Latest LTS: Full Regression<br>Older LTS: Core Testing | 
| Recommended (if resource available) | Talos | Latest LTS: Core Testing                            |   
| Optional (if resource available) | Rocky, Oracle, ... | Latest LTS: Core Testing                            |                                    |  