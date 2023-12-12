* Don't bump the min version of the Kubernetes version, until our new features rely on a specific min K8s version.
* Continue mentioning the min version as usual (it's 1.21 now), but only test the actively supported K8s versions (1.26, 1.27, 1.28 now).
  * This can let us a clear idea QA should test. Align with the upstream.
* Update doc with all versions we supported, but highlight the versions that will be verified in each release as OS distro. 
* Update Kubernetes client libs independent from the min version. It was assumed backward-compatible. 
