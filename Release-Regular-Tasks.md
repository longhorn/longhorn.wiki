## General Tasks

### Feature/Minor & Patch Release 
https://github.com/longhorn/longhorn/blob/master/.github/ISSUE_TEMPLATE/release.md

### Hotfix Release

https://github.com/longhorn/longhorn/blob/master/.github/ISSUE_TEMPLATE/hotfix.md

## QA Tasks

### Feature/Minor Release

- Use the latest versions of the OS and K8s/RKE2/K3s distros for testing, including updating documentation and testing pipelines.  
- Set up a new testing pipeline for the upcoming release.

### Patch Release

- Use the latest versions of the OS (SLES & SLE Micro only) and K8s/RKE2/K3s latest distros for testing, including updating documentation and testing pipelines.

## Post Release

### Rancher Chart Release

No need to release to Rancher EOL or maintenance branches. Longhorn supports only two active Rancher branches.

## References

- [OS Distro Update Policy](https://github.com/longhorn/longhorn/wiki/Version-Update-Policy#os-distro-version-update)