Since we will synchronize different repositories during the release process, the contribution should follow the guideline below:
1. For manager/engine/UI/instance manager/share manager, contribute to the related repo master branch.
    1. Master branch is the dev branch for those repos.
1. For backupstore/go-iscsi-helper etc dependencies:
    1. Submit a PR to the repo
    2. Submit draft PRs to the related manager/engine etc repo, which contains the change but from the contributor's private repo
    3. Once the PR in the dependence component is merged, update the main PR pointed to the new commit of the repo for dependency
1. For any YAML file change, contribute to the Longhorn manager repo.
    1. Including install/uninstall/preinstall/example etc.
    1. Except for the example backupstore YAML files, which is synchronized from Longhorn test repo.
1. For Helm charts, contribute to [longhorn/longhorn](https://github.com/longhorn/longhorn) branch for the upcoming release.
    1. Master branch is the stable branch for `longhorn/longhorn`
    1. `longhorn/charts` will be synchronized from `longhorn/longhorn` once a new release was published.