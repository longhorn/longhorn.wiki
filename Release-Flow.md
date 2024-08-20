## Preview Release (RC)

1. (optional) For each major release such as v1.7.0, create a v1.7.x branch in each Longhorn component repo by using the [Create Longhorn Repository branches](https://github.com/longhorn/release/actions/workflows/create-repo-branches.yml) workflow.

1. Trigger Preview Release build workflow

   Navigate to [longhorn/release/Actions](https://github.com/longhorn/release/actions/workflows/release-preview.yml) > Preview Release > Run Workflow.

1. For Preview Release, the workflow will create a draft release on longhorn repo, and PRs to longhorn and charts repos will be automatically merged. We only need to mark the draft release to preview release on longhorn repo.

## Release

Trigger Preview Release build workflow

1. Navigate to [longhorn/release/Actions](https://github.com/longhorn/release/actions/workflows/release-preview.yml) > Preview Release > Run Workflow.

2. Run core testing (install, upgrade) for the GA build (QA Captain)

3. Verify longhorn chart PR to ensure all artifacts are ready for GA 

4. Prepare release note (longhorn/longhorn) PR

5. Prepare official document (longhorn/website) update PR

## Post-Release
### Vulnerable Scan 
1. When a version is marked as stable, update https://github.com/longhorn/longhorn/blob/master/support-versions.txt. This file will be used by the security team to help us scan vulnerable issues and report to the SUSE vulnerable database.
2. When versions are out of support, remove them from https://github.com/longhorn/longhorn/blob/master/support-versions.txt.