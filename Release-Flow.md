Before starting the release flow, create a RELEASE ticket in https://github.com/longhorn/longhorn/blob/master/.github/ISSUE_TEMPLATE/release.md.

## Release
### Preview Release (RC)

1. (optional) For each major release such as v1.7.0, create a v1.7.x branch in each Longhorn component repo by using the [Create Longhorn Repository branches](https://github.com/longhorn/release/actions/workflows/create-repo-branches.yml) workflow.

1. Trigger Preview Release build workflow

   Navigate to [longhorn/release/Actions](https://github.com/longhorn/release/actions/workflows/release-preview.yml) > Preview Release > Run Workflow.

1. For Preview Release, the workflow will create a draft release on longhorn repo, and PRs to longhorn and charts repos will be automatically merged. We only need to mark the draft release to preview release on longhorn repo.

### Release and Post Release

Follow the steps and requirements in the [RELEASE ticket](https://github.com/longhorn/longhorn/blob/master/.github/ISSUE_TEMPLATE/release.md). 


## Rancher Chart Release

- Stop Rancher Chart release for `v<x.y-1.z>` after `v<x.y.0>` is released
