> Issues targeted for this release - [List of Github issues](https://github.com/longhorn/longhorn/issues?q=is%3Aopen+is%3Aissue+milestone%3Av1.5.2)

> Contributor is testing: Chris, Yang, Roger, Nitendra, Khushboo

# Testing Version: v1.5.2-rc1, v1.5.2-rc2, v1.5.2-rc3

## e2e Pipelines

✅ - Analyze test result of SLES on 1.5.x (AMD) - Roger
> [v1.5.2-rc3](https://ci.longhorn.io/job/public/job/v1.5.x/job/v1.5.x-longhorn-tests-sles-amd64/175/): 2 failures.

✅ - Analyze test result of SLES on 1.5.x (ARM) - Roger
> [v1.5.2-rc3](https://ci.longhorn.io/job/public/job/v1.5.x/job/v1.5.x-longhorn-tests-sles-arm64/170/): 0 failure.

✅ - Analyze upgrade test result of SLES on 1.5.x (AMD) - Yang
> [v1.5.2-rc3](https://ci.longhorn.io/job/public/job/v1.5.x/job/v1.5.x-longhorn-upgrade-tests-sles-amd64/168/): 2 failures

✅ - Analyze upgrade test result of SLES on 1.5.x (ARM) - Yang
> [v1.5.2-rc3](https://ci.longhorn.io/job/public/job/v1.5.x/job/v1.5.x-longhorn-upgrade-tests-sles-arm64/168/): 0 failure

## Non-e2e Pipelines

✅ - Benchmark (compare with 1.4.4) - Chris
> [RC3](https://ci.longhorn.io/job/private/job/longhorn-benchmark-test/100/) ✅ 

✅ - Air-Gap (manifest, helm chart) - Chris
> RC1 [manifest](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/5156/), [helm chart](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/5157/)
>
> RC3 [manifest](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/5198/), [helm chart](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/5199/) ✅
>
✅ - Vulnerability scanning - Nitendra

> Build [1196](https://ci.longhorn.io/job/private/job/image-security-scan/1196/) : `78 High , 0 Critical`

> Build [1204](https://ci.longhorn.io/job/private/job/image-security-scan/1204/) : ✅ 72 HIGH, 0 CRITICAL [v1.5.2.-rc3](https://ci.longhorn.io/job/private/job/image-security-scan/1204/testReport/)

✅ - Negative Testing - Yang

- Reboot Volume Node While Workload Heavy Writing (with RWO & RWX)
> [RC3](https://ci.longhorn.io/job/private/job/longhorn-e2e-test/59) ✅

- Power Off Volume Node For More Than Pod Eviction Timeout While Workload Heavy Writing
> [RC3](https://ci.longhorn.io/job/private/job/longhorn-e2e-test/59) ✅

- Reboot Volume Node While Replica Rebuilding
> [RC3](https://ci.longhorn.io/job/private/job/longhorn-e2e-test/59) ✅

- Reboot Replica Node While Replica Rebuilding
> [RC3](https://ci.longhorn.io/job/private/job/longhorn-e2e-test/60/) ✅

- Restart Cluster While Workload Heavy Writing
> [RC3](https://ci.longhorn.io/job/private/job/longhorn-e2e-test/60/) ✅

- ~~Reboot Volume Node While Heavy Writing And Recurring Jobs Exist~~
> Not possible to run since https://github.com/longhorn/longhorn-tests/pull/1539 isn't merged

## Manual Tests

✅ - [Replica Rebuilding](https://longhorn.github.io/longhorn-tests/manual/pre-release/ha/replica-rebuilding/) - Roger
> RC2 ✅

> RC3 ✅

✅ - [Node drain and deletion test](https://longhorn.github.io/longhorn-tests/manual/pre-release/node-not-ready/node-down/node-drain-deletion/) - Chris
> RC3 ✅

✅ - [Single replica node down](https://longhorn.github.io/longhorn-tests/manual/pre-release/node-not-ready/node-down/single-replica-node-down/) - Yang
> RC2 ✅
> RC3 ✅

✅ - [Uninstallation Checks](https://longhorn.github.io/longhorn-tests/manual/pre-release/uninstallation/uninstallation-checks/) - Nitendra

> RC1 
> RC3 ✅

✅❌ - [Kubernetes upgrade test](https://longhorn.github.io/longhorn-tests/manual/pre-release/upgrade/kubernetes-upgrade-test/) - Nitendra

✅ - [Longhorn upgrade test](https://longhorn.github.io/longhorn-tests/manual/pre-release/upgrade/longhorn-upgrade-test/) - Chris
> RC3 ✅ (v1.4.4, v1.5.1 to v1.5.2-rc3)
>
✅ - [Test Longhorn components recovery](https://longhorn.github.io/longhorn-tests/manual/pre-release/resiliency/test-longhorn-component-recovery/) - Roger
> RC2 ✅

> RC3 ✅

✅❌ - [Test backup listing S3/NFS](https://longhorn.github.io/longhorn-tests/manual/pre-release/stress/backup-listing/) - Nitendra

> Case 1 : ✅

> RC3 - Case 2 ✅

✅ - [Test System Upgrade with New Instance Manager](https://longhorn.github.io/longhorn-tests/manual/pre-release/upgrade/upgrade-with-new-instance-manager/) - Roger
> RC3 ✅

✅ - [Test system upgrade with a new storage class being default](https://longhorn.github.io/longhorn-tests/manual/pre-release/upgrade/upgrade-with-customized-storage-class/) - Chris
> RC2 ✅ 
> RC3 ✅
>

✅ - [Test Engine Crash During Live Upgrade](https://longhorn.github.io/longhorn-tests/manual/pre-release/upgrade/engine-crash-during-live-upgrade/) - Nitendra

> RC3 ✅

✅ - [DR volume live upgrade and rebuild](https://longhorn.github.io/longhorn-tests/manual/pre-release/backup-and-restore/dr-volume-live-upgrade-and-rebuild/) - Yang
> RC2 ✅
> RC3 ✅

✅ - [Test backup functionality on google cloud and other s3 interop providers.](https://longhorn.github.io/longhorn-tests/manual/pre-release/backup-and-restore/google-cloud-s3-interop-backups/) - Yang
> RC2 ✅
> RC3 ✅


## Chart Testing

✅❌ - v2.7.x Rancher - Khushboo, Roger

       Prereq: Set Concurrent Automatic Engine Upgrade Per Node Limit to 0
       Test steps:
       1. Fresh installation
       2. Uninstallation
       3. Upgrade from v1.4.4
       4. Upgrade from v1.5.1

✅ - Longhorn Chart - Chris

       Prereq: Set Concurrent Automatic Engine Upgrade Per Node Limit to greater than 0
       Test steps:
       1. Fresh installation
       2. Uninstallation
       3. Upgrade from v1.4.4
       4. Upgrade from v1.5.1
> RC1 ❌ upgrade fail for longhorn-manager CrashLoopBackoff [6653](https://github.com/longhorn/longhorn/issues/6653#issuecomment-1782597524)
>
> RC2 ✅
>
> RC3 ✅