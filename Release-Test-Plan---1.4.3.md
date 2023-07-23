> Issues targeted for this release - [List of Github issues](https://github.com/longhorn/longhorn/issues?q=is%3Aopen+is%3Aissue+milestone%3Av1.4.3)

> QAs: Chris, Yang, Roger, Khushboo

# Testing Version: v1.4.3-rc1, 1.4.3-rc2

## e2e Pipelines

✅ - Analyze test result of SLES on 1.4.x (AMD) - Chris

> [v1.4.3-rc1](https://ci.longhorn.io/job/public/job/v1.4.x/job/v1.4.x-longhorn-tests-sles-amd64/219/#showFailuresLink): 4 failures

> [v1.4.3-rc2](https://ci.longhorn.io/job/public/job/v1.4.x/job/v1.4.x-longhorn-tests-sles-amd64/232/): 2 failures

✅ - Analyze test result of SLES on 1.4.x (ARM) - Chris

> [v1.4.3-rc1](https://ci.longhorn.io/job/public/job/v1.4.x/job/v1.4.x-longhorn-tests-sles-arm64/210/testReport/): 2 failures

> [v1.4.3-rc2](https://ci.longhorn.io/job/public/job/v1.4.x/job/v1.4.x-longhorn-tests-sles-arm64/225/): 3 failures

✅ - Analyze upgrade test result of SLES on 1.4.x (AMD) - Yang

> [v1.4.3-rc1](https://ci.longhorn.io/job/public/job/v1.4.x/job/v1.4.x-longhorn-upgrade-tests-sles-amd64/215/): 4 failures

> [v1.4.3-rc2](https://ci.longhorn.io/job/public/job/v1.4.x/job/v1.4.x-longhorn-upgrade-tests-sles-amd64/232/): 2 failures

✅ - Analyze upgrade test result of SLES on 1.4.x (ARM) - Yang

> [v1.4.3-rc1](https://ci.longhorn.io/job/public/job/v1.4.x/job/v1.4.x-longhorn-upgrade-tests-sles-arm64/207/): 4 failures

> [v1.4.3-rc2](https://ci.longhorn.io/job/public/job/v1.4.x/job/v1.4.x-longhorn-upgrade-tests-sles-arm64/224/): 3 failures

✅ - Analyze two stage test result of SLES on 1.4.x (AMD) 1.2.6 → 1.3.3 → 1.4.3-rc - Roger

> [v1.4.3-rc1](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4401/): 6 failures

> [v1.4.3-rc2](https://ci.longhorn.io/job/public/job/v1.4.x/job/v1.4.x-longhorn-upgrade-tests-sles-amd64/233/): 2 failures

✅ - Analyze two stage test result of SLES on 1.4.x (ARM) 1.2.6 → 1.3.3 → 1.4.3-rc - Roger

> [v1.4.3-rc1](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4402/): 6 failures

> [v1.4.3-rc2](https://ci.longhorn.io/job/public/job/v1.4.x/job/v1.4.x-longhorn-upgrade-tests-sles-arm64/229/): 2 failures

## Non-e2e Pipelines

✅ - Benchmark (compare with 1.4.1) - Yang

> v1.4.3-rc1 ✅

> v1.4.3-rc2 ✅

✅ - Air-Gap (manifest, helm chart) - Chris

> v1.4.3-rc1 [manifest](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4410/), [chart](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4411/) ✅

> v1.4.3-rc2 [manifest](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4562/), [chart](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4563/) ✅

✅ - Vulnerability scanning - Roger

> [v1.4.3-rc1](https://ci.longhorn.io/job/private/job/image-security-scan/1051/): 71 HIGH, 0 CRITICAL

> [v1.4.3-rc2](https://ci.longhorn.io/job/private/job/image-security-scan/1064/): 67 HIGH, 0 CRITICAL

✅ - Negative Testing - Roger

> v1.4.3-rc1
![Screenshot_20230705_231038](https://github.com/longhorn/longhorn/assets/104337648/615aa035-a2e8-4c8d-9e6a-66e46d14add6)


## Manual Testing

### **HA:**

✅ - [Replica Rebuilding](https://longhorn.github.io/longhorn-tests/manual/pre-release/ha/replica-rebuilding/) - Roger, Nitendra

> v1.4.3-rc1 ✅

> v1.4.3-rc2 ✅

✅ - Recurring job interruption - Khushboo
> Interrupting a recurring backup job with whole cluster down

✅ - [HA Volume Migration](https://longhorn.github.io/longhorn-tests/manual/pre-release/ha/ha-volume-migration/) - Yang

> v1.4.3-rc1 ✅

### **Node not ready:**

✅ - Entire cluster down - Khushboo
> v1.4.3-rc1

✅ - [Node drain and deletion test](https://longhorn.github.io/longhorn-tests/manual/pre-release/node-not-ready/node-down/node-drain-deletion/) - Chris

> v1.4.3-rc1

✅ - [Single replica node down](https://longhorn.github.io/longhorn-tests/manual/pre-release/node-not-ready/node-down/single-replica-node-down/) - Chris

> v1.4.3-rc1

### **Uninstall:**

✅ - [Uninstallation Checks](https://longhorn.github.io/longhorn-tests/manual/pre-release/uninstallation/uninstallation-checks/) - Yang, Nitendra

> v1.4.3-rc1 ✅

> v1.4.3-rc2 ✅

### **Upgrade:**

✅ - [Kubernetes upgrade test](https://longhorn.github.io/longhorn-tests/manual/pre-release/upgrade/kubernetes-upgrade-test/) - Chris

> from v1.26.6+k3s1 to v1.27.3+k3s1, from v1.25.10+rke2r1 to v1.26.5+rke2r1 ✅

> v1.4.3-rc1 ✅

> v1.4.3-rc2 (Check volume restore after upgrade) ✅

✅ - [Longhorn upgrade test](https://longhorn.github.io/longhorn-tests/manual/pre-release/upgrade/longhorn-upgrade-test/) - Yang

> from v1.3.3 to v1.4.3-rc1, from v1.4.2 to v1.4.3-rc1 ✅

> from v1.3.3 to v1.4.3-rc2, from v1.4.2 to v1.4.3-rc2 ✅

> v1.4.3-rc2 (Check volume restore after upgrade)

## Chart Testing

✅ - v2.7.x Rancher - Khushboo, Roger

       Prereq: Set Concurrent Automatic Engine Upgrade Per Node Limit to 0
       Test steps:
       1. Fresh installation
       2. Uninstallation
       3. Upgrade from v1.3.3
       4. Upgrade from v1.4.2
> v2.7.5 Rancher + v1.4.3

✅ - Longhorn Chart - Roger

       Prereq: Set Concurrent Automatic Engine Upgrade Per Node Limit to greater than 0
       Test steps:
       1. Fresh installation
       2. Uninstallation
       3. Upgrade from v1.3.3
       4. Upgrade from v1.4.2

> ✅ - RC1

> ✅ - RC2
