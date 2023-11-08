> Issues targeted for this release - [List of Github issues](https://github.com/longhorn/longhorn/issues?q=is%3Aopen+is%3Aissue+milestone%3Av1.4.4)

> Contributor is testing: Chris, Yang, Roger, Nitendra, Khushboo

# Testing Version: v1.4.4-rc1, v1.4.4-rc2

## e2e Pipelines

✅ - Analyze test result of SLES on 1.4.x (AMD) - Nitendra
> Build [334](https://ci.longhorn.io/job/public/job/v1.4.x/job/v1.4.x-longhorn-tests-sles-amd64/334/) : [2 failed](https://ci.longhorn.io/job/public/job/v1.4.x/job/v1.4.x-longhorn-tests-sles-amd64/334/testReport/)

> tests.test_basic.test_aws_iam_role_arn failed on SLES on 1.4.x (AMD) #[6912](https://github.com/longhorn/longhorn/issues/6912)

> test_csi_umount_when_longhorn_block_device_is_disconnected_unexpectedly #[6533](https://github.com/longhorn/longhorn/issues/6533)
>
> Build [348](https://ci.longhorn.io/job/public/job/v1.4.x/job/v1.4.x-longhorn-tests-sles-amd64/348/testReport/) (RC2) : 1 fail
>
> test_csi_umount_when_longhorn_block_device_is_disconnected_unexpectedly #[6533](https://github.com/longhorn/longhorn/issues/6533)

✅ - Analyze test result of SLES on 1.4.x (ARM) - Nitendra
> Build [324](https://ci.longhorn.io/job/public/job/v1.4.x/job/v1.4.x-longhorn-tests-sles-arm64/324/) : [ 2 failed](https://ci.longhorn.io/job/public/job/v1.4.x/job/v1.4.x-longhorn-tests-sles-arm64/324/testReport/)

> tests.test_basic.test_default_storage_class_syncup failed on SLES on 1.4.x (ARM)  #[6913](https://github.com/longhorn/longhorn/issues/6913)

> test_csi_umount_when_longhorn_block_device_is_disconnected_unexpectedly #[6533](https://github.com/longhorn/longhorn/issues/6533)
>
> Build [336](https://ci.longhorn.io/job/public/job/v1.4.x/job/v1.4.x-longhorn-tests-sles-arm64/336/testReport/) (RC2) : 1 fail
>
> test_csi_umount_when_longhorn_block_device_is_disconnected_unexpectedly #[6533](https://github.com/longhorn/longhorn/issues/6533)

✅- Analyze upgrade test result of SLES on 1.4.x (AMD) - Chris
> Build [335](https://ci.longhorn.io/job/public/job/v1.4.x/job/v1.4.x-longhorn-upgrade-tests-sles-amd64/335/) : 1 fail
>
> Build [344](https://ci.longhorn.io/job/public/job/v1.4.x/job/v1.4.x-longhorn-upgrade-tests-sles-amd64/344/) (RC2) : 1 fail
>
> test_csi_umount_when_longhorn_block_device_is_disconnected_unexpectedly #[6533](https://github.com/longhorn/longhorn/issues/6533)

✅ - Analyze upgrade test result of SLES on 1.4.x (ARM) - Chris
> Build [328](https://ci.longhorn.io/job/public/job/v1.4.x/job/v1.4.x-longhorn-upgrade-tests-sles-arm64/328/) : 1 fail
>
> Build [337](https://ci.longhorn.io/job/public/job/v1.4.x/job/v1.4.x-longhorn-upgrade-tests-sles-arm64/337/) (RC2) : 1 fail
>
> test_csi_umount_when_longhorn_block_device_is_disconnected_unexpectedly #[6533](https://github.com/longhorn/longhorn/issues/6533)

## Non-e2e Pipelines

✅ - Benchmark (compare with 1.4.3) - Chris 
> [RC1](https://ci.longhorn.io/job/private/job/longhorn-benchmark-test/94/) ✅ [RC2](https://ci.longhorn.io/job/private/job/longhorn-benchmark-test/96/) ✅

✅ - Air-Gap (manifest, helm chart) - Roger
> RC1 - [manifest](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/5027/), [chart](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/5028/) ✅

> RC2 - [manifest](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/5114/), [chart](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/5115/) ✅

✅ - Vulnerability scanning - Nitendra
> Build [1181](https://ci.longhorn.io/job/private/job/image-security-scan/1181/) : ✅ 66 HIGH, 0 CRITICAL [v1.4.4.-rc1](https://ci.longhorn.io/job/private/job/image-security-scan/1181/testReport/)

> Build [1190](https://ci.longhorn.io/job/private/job/image-security-scan/1190/) : ✅ 69 HIGH, 0 CRITICAL [v1.4.4.-rc2](https://ci.longhorn.io/job/private/job/image-security-scan/1190/testReport/)

✅ - Negative Testing - Yang

- Reboot Volume Node While Workload Heavy Writing
> [RC1](https://ci.longhorn.io/job/private/job/longhorn-e2e-test/32/) ✅

> [RC2](https://ci.longhorn.io/job/private/job/longhorn-e2e-test/49) ✅

- Power Off Volume Node For More Than Pod Eviction Timeout While Workload Heavy Writing
> [RC1](https://ci.longhorn.io/job/private/job/longhorn-e2e-test/32/) ✅

> [RC2](https://ci.longhorn.io/job/private/job/longhorn-e2e-test/48) ✅

- Reboot Volume Node While Replica Rebuilding
> [RC1](https://ci.longhorn.io/job/private/job/longhorn-e2e-test/32/) ✅

> [RC2](https://ci.longhorn.io/job/private/job/longhorn-e2e-test/48) ✅

- Reboot Replica Node While Replica Rebuilding
> [RC1](https://ci.longhorn.io/job/private/job/longhorn-e2e-test/35/) ✅

> [RC2](https://ci.longhorn.io/job/private/job/longhorn-e2e-test/49) ✅

- Restart Cluster While Workload Heavy Writing
> [RC1](https://ci.longhorn.io/job/private/job/longhorn-e2e-test/34/) ❌

> [RC2](https://ci.longhorn.io/job/private/job/longhorn-e2e-test/49) ✅

> https://github.com/longhorn/longhorn/issues/6924

- ~~Reboot Volume Node While Heavy Writing And Recurring Jobs Exist~~

> This isn't going to work since the corresponding PR hasn't merged yet: https://github.com/longhorn/longhorn-tests/pull/1539 

## Manual Tests

✅ - Reboot Volume node while RWX workload heavy writing - Yang
> RC2 ✅

✅ - [Pull backup created by another Longhorn system](https://longhorn.github.io/longhorn-tests/manual/pre-release/backup-and-restore/pull-backup-created-by-another-longhorn/) - Yang
> RC1 ✅

> RC2 ✅

✅ - [Replica Rebuilding](https://longhorn.github.io/longhorn-tests/manual/pre-release/ha/replica-rebuilding/) - Roger
> RC1 ✅

> RC2 ✅

✅ - [Node drain and deletion test](https://longhorn.github.io/longhorn-tests/manual/pre-release/node-not-ready/node-down/node-drain-deletion/) - Roger
> RC1 ✅

> RC2 ✅

✅ - [Single replica node down](https://longhorn.github.io/longhorn-tests/manual/pre-release/node-not-ready/node-down/single-replica-node-down/) - Chris
> RC1 ✅

✅❌ - [Uninstallation Checks](https://longhorn.github.io/longhorn-tests/manual/pre-release/uninstallation/uninstallation-checks/) - Nitendra
> [6895](https://github.com/longhorn/longhorn/issues/6895)

✅ - [Kubernetes upgrade test](https://longhorn.github.io/longhorn-tests/manual/pre-release/upgrade/kubernetes-upgrade-test/) - Chris
> from v1.27.3+k3s1 to v1.28.2+k3s1, from v1.25.10+rke2r1 to v1.26.8+rke2r1 - RC1 ✅ RC2 ✅

✅ - [Longhorn upgrade test](https://longhorn.github.io/longhorn-tests/manual/pre-release/upgrade/longhorn-upgrade-test/) - Nitendra

> RC1 ✅
> RC2 ✅

✅ - [Test Longhorn components recovery](https://longhorn.github.io/longhorn-tests/manual/pre-release/resiliency/test-longhorn-component-recovery/) - Chris
> RC1 ✅ RC2 ✅

✅ - [Test Backing Image during Longhorn upgrade](https://longhorn.github.io/longhorn-tests/manual/pre-release/upgrade/backing-image-during-upgrade/) - Roger
> RC1 ✅

> RC2 ✅

✅ - [Test Engine Crash During Live Upgrade](https://longhorn.github.io/longhorn-tests/manual/pre-release/upgrade/engine-crash-during-live-upgrade/) - Nitendra
> RC1 ✅
> RC2 ✅

✅ - [Test system upgrade with a new storage class being default](https://longhorn.github.io/longhorn-tests/manual/pre-release/upgrade/upgrade-with-customized-storage-class/) - Chris
> RC1 ✅ RC2 ✅


## Chart Testing

✅ - v2.7.x Rancher - Khushboo

       Prereq: Set Concurrent Automatic Engine Upgrade Per Node Limit to 0
       Test steps:
       1. Fresh installation
       2. Uninstallation
       3. Upgrade from v1.3.3
       4. Upgrade from v1.4.3

✅ - v2.8.x Rancher - Roger

       Prereq: Set Concurrent Automatic Engine Upgrade Per Node Limit to 0
       Test steps:
       1. Fresh installation
       2. Uninstallation
       3. Upgrade from v1.4.3

✅ - Longhorn Chart - Chris

       Prereq: Set Concurrent Automatic Engine Upgrade Per Node Limit to greater than 0
       Test steps:
       1. Fresh installation
       2. Uninstallation
       3. Upgrade from v1.4.3
       4. Upgrade from v1.4.4
> RC2 ✅
