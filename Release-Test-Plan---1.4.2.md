> Issues targeted for this release - [List of Github issues](https://github.com/longhorn/longhorn/issues?q=is%3Aopen+is%3Aissue+milestone%3Av1.4.2)

> QAs: Chris, Yang, Roger, Khushboo, Ray

# Testing Version: v1.4.2-rc1

## e2e Pipelines

✅ - Analyze test result of SLES on 1.4.x (AMD) - Chris
> [v1.4.2-rc1](https://ci.longhorn.io/job/public/job/v1.4.x/job/v1.4.x-longhorn-tests-sles-amd64/160/): 3 failures

✅ - Analyze test result of SLES on 1.4.x (ARM) - Chris
> [v1.4.2-rc1](https://ci.longhorn.io/job/public/job/v1.4.x/job/v1.4.x-longhorn-tests-sles-arm64/151/): 2 failures

✅ - Analyze upgrade test result of SLES on 1.4.x (AMD) - Yang
> [v1.4.2-rc1](https://ci.longhorn.io/job/public/job/v1.4.x/job/v1.4.x-longhorn-upgrade-tests-sles-amd64/): 4 failures

✅ - Analyze upgrade test result of SLES on 1.4.x (ARM) - Yang
> [v1.4.2-rc1](https://ci.longhorn.io/job/public/job/v1.4.x/job/v1.4.x-longhorn-upgrade-tests-sles-arm64/155/): 2 failures

❌ - Analyze test result of SLE Micro on 1.4.x (AMD) - Roger
> [v1.4.2-rc1](https://ci.longhorn.io/job/public/job/master/job/sle-micro/job/amd64/job/longhorn-tests-sle-micro-amd64/4/): 5 failures.
>
> Four of them were due to flaky tests that are already documented in issue [#5459](https://github.com/longhorn/longhorn/issues/5459).
> 
> The remaining issue with SLE Micro has been reported in issue [#5909](https://github.com/longhorn/longhorn/issues/5909).

❌ - Analyze test result of SLE Micro on 1.4.x (ARM) - Roger
> [v1.4.2-rc1](https://ci.longhorn.io/job/public/job/master/job/sle-micro/job/arm64/job/longhorn-tests-sle-micro-arm64/4/): 4 failures.
>
> Three of them were due to flaky tests that are already documented in issue [#5459](https://github.com/longhorn/longhorn/issues/5459).
>
> The remaining issue with SLE Micro has been reported in issue [#5909](https://github.com/longhorn/longhorn/issues/5909).


✅ - Analyze two stage test result of SLES on 1.4.x (AMD) 1.2.6 → 1.3.2 → 1.4.2-rc - Chris
> [v1.4.2-rc1](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/3754/#showFailuresLink): 5 failures

✅ - Analyze two stage test result of SLES on 1.4.x (ARM) 1.2.6 → 1.3.2 → 1.4.2-rc - Chris
> [v1.4.2-rc1](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/3749/#showFailuresLink): 6 failures

## Non-e2e Pipelines

✅ - Benchmark (compare with 1.4.1) - Yang
> [benchmark test v1.4.1 vs v1.4.2-rc1](https://confluence.suse.com/display/LON/benchmark+test+v1.4.1+vs+v1.4.2-rc1)

✅ - Air-Gap ([manifest](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/3744/), [helm chart](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/3746), ~rancher chart~) - Roger
  > ✅ RC1

✅ - Vulnerability scanning - Yang
> [v1.4.2-rc1](https://ci.longhorn.io/job/private/job/image-security-scan/990/): 70 HIGH, 0 CRITICAL

## Manual Testing

### **HA:**

✅ - [Replica Rebuilding](https://longhorn.github.io/longhorn-tests/manual/pre-release/ha/replica-rebuilding/) - Roger
> ✅ RC1

### **Node not ready:**

✅ - Entire cluster down - Chris
> After entire cluster down(include control plane), power up all nodes wait them ready, deployment data intact, e2e core test cases all passed.

✅ - [Test kubelet restart on a node of the cluster](https://longhorn.github.io/longhorn-tests/manual/pre-release/node-not-ready/kubelet-restart/kubelet-restart-on-a-node/) - Yang

✅ - [Node disconnection test](https://longhorn.github.io/longhorn-tests/manual/pre-release/node-not-ready/node-disconnection/node-disconnection/) - Roger
> ✅ RC1

✅ - [The node the restore volume attached to is down](https://longhorn.github.io/longhorn-tests/manual/pre-release/node-not-ready/node-down/restore-volume-node-down/) - Chris

✅ - [Node drain and deletion test](https://longhorn.github.io/longhorn-tests/manual/pre-release/node-not-ready/node-down/node-drain-deletion/) - Yang

✅ - [Physical node down](https://longhorn.github.io/longhorn-tests/manual/pre-release/node-not-ready/node-down/physical-node-down/) - Roger
> Need to update test case https://github.com/longhorn/longhorn/issues/5900.

✅ - [Single replica node down](https://longhorn.github.io/longhorn-tests/manual/pre-release/node-not-ready/node-down/single-replica-node-down/) - Chris

✅ - [Physical node reboot](https://longhorn.github.io/longhorn-tests/manual/pre-release/node-not-ready/node-restart/physical-node-reboot/) - Yang

### **Resiliency:**

✅ - [Test Longhorn components recovery](https://longhorn.github.io/longhorn-tests/manual/pre-release/resiliency/test-longhorn-component-recovery/) - Roger

✅ - [Uninstallation Checks](https://longhorn.github.io/longhorn-tests/manual/pre-release/uninstallation/uninstallation-checks/) - Chris

### **Upgrade:**

✅ - [Test Engine Crash During Live Upgrade](https://longhorn.github.io/longhorn-tests/manual/pre-release/upgrade/engine-crash-during-live-upgrade/) - Yang

✅ - [Kubernetes upgrade test](https://longhorn.github.io/longhorn-tests/manual/pre-release/upgrade/kubernetes-upgrade-test/) - Roger

✅ - [Longhorn upgrade test](https://longhorn.github.io/longhorn-tests/manual/pre-release/upgrade/longhorn-upgrade-test/) - Chris

## Chart Testing

✅❌ - v2.6.x Rancher - Chris

       Prereq: Set Concurrent Automatic Engine Upgrade Per Node Limit to greater than 0
       Test steps:
       1. Fresh installation
       2. Uninstallation
       3. Upgrade from v1.3.3
       4. Upgrade from v1.4.1

✅❌ - v2.7.x Rancher - Yang

       Prereq: Set Concurrent Automatic Engine Upgrade Per Node Limit to 0
       Test steps:
       1. Fresh installation
       2. Uninstallation
       3. Upgrade from v1.3.3
       4. Upgrade from v1.4.1

✅ - Longhorn Chart - Roger
> ✅ RC1

       Prereq: Set Concurrent Automatic Engine Upgrade Per Node Limit to greater than 0
       Test steps:
       1. Fresh installation
       2. Uninstallation
       3. Upgrade from v1.3.3
       4. Upgrade from v1.4.1

## RobotFramework
### Node not ready
* Kubelet restart
  * ![image](https://github.com/longhorn/longhorn/assets/17548901/edd72c11-0669-4858-b27b-c1c7089e5262)
  * ![image](https://github.com/longhorn/longhorn/assets/17548901/5db2f40f-e170-42a6-a1f5-0d9258e8afeb)

***
