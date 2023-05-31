> Issues targeted for this release - [List of Github issues](https://github.com/longhorn/longhorn/issues?q=is%3Aopen+is%3Aissue+milestone%3Av1.5.0)

> QAs: Chris, Yang, Roger, Khushboo, Ray

# Testing Version: v1.4.2-rc1

## e2e Pipelines

✅❌ - Analyze test result of SLES on 1.5.x (AMD) - Roger

✅❌ - Analyze test result of SLES on 1.5.x (ARM) - Roger

✅❌ - Analyze upgrade test result of SLES on 1.5.x (AMD) - Yang

✅❌ - Analyze upgrade test result of SLES on 1.5.x (ARM) - Yang

✅❌ - Analyze test result of SLE Micro on 1.5.x (AMD) - Roger

✅❌ - Analyze test result of SLE Micro on 1.5.x (ARM) - Roger

✅❌ - Analyze two stage test result of SLES on 1.4.x (AMD) 1.3.2 → 1.4.2 → 1.5.0-rc - Chris

✅❌ - Analyze two stage test result of SLES on 1.4.x (ARM) 1.3.2 → 1.4.2 → 1.5.0-rc - Chris

## Non-e2e Pipelines

✅❌ - Benchmark (compare with 1.4.1) - Yang

✅❌ - Air-Gap ([manifest](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/3744/), [helm chart] - Chris

✅❌ - Vulnerability scanning - Chris

## Manual Testing

### **HA:**

✅❌ - [Replica Rebuilding](https://longhorn.github.io/longhorn-tests/manual/pre-release/ha/replica-rebuilding/) - Yang

### **Node not ready:**

✅❌ - Entire cluster down - Khushboo
> After entire cluster down(include control plane), power up all nodes wait them ready, deployment data intact, e2e core test cases all passed.

✅❌ - [Test kubelet restart on a node of the cluster](https://longhorn.github.io/longhorn-tests/manual/pre-release/node-not-ready/kubelet-restart/kubelet-restart-on-a-node/) - Roger

✅❌ - [Node disconnection test](https://longhorn.github.io/longhorn-tests/manual/pre-release/node-not-ready/node-disconnection/node-disconnection/) - Chris

✅❌ - [The node the restore volume attached to is down](https://longhorn.github.io/longhorn-tests/manual/pre-release/node-not-ready/node-down/restore-volume-node-down/) - Yang

✅❌ - [Node drain and deletion test](https://longhorn.github.io/longhorn-tests/manual/pre-release/node-not-ready/node-down/node-drain-deletion/) - Roger

✅❌ - [Physical node down](https://longhorn.github.io/longhorn-tests/manual/pre-release/node-not-ready/node-down/physical-node-down/) - Chris

✅❌ - [Single replica node down](https://longhorn.github.io/longhorn-tests/manual/pre-release/node-not-ready/node-down/single-replica-node-down/) - Yang

✅❌ - [Physical node reboot](https://longhorn.github.io/longhorn-tests/manual/pre-release/node-not-ready/node-restart/physical-node-reboot/) - Roger

### **Resiliency:**

✅❌ - [Test Longhorn components recovery](https://longhorn.github.io/longhorn-tests/manual/pre-release/resiliency/test-longhorn-component-recovery/) - Chris

✅❌ - [Uninstallation Checks](https://longhorn.github.io/longhorn-tests/manual/pre-release/uninstallation/uninstallation-checks/) - Yang

### **Upgrade:**

✅❌ - [Test Engine Crash During Live Upgrade](https://longhorn.github.io/longhorn-tests/manual/pre-release/upgrade/engine-crash-during-live-upgrade/) - Roger

✅❌ - [Kubernetes upgrade test](https://longhorn.github.io/longhorn-tests/manual/pre-release/upgrade/kubernetes-upgrade-test/) - Chris

✅❌ - [Longhorn upgrade test](https://longhorn.github.io/longhorn-tests/manual/pre-release/upgrade/longhorn-upgrade-test/) - Yang

## Chart Testing

✅❌ - v2.7.x Rancher - Khushboo

       Prereq: Set Concurrent Automatic Engine Upgrade Per Node Limit to 0
       Test steps:
       1. Fresh installation
       2. Uninstallation
       3. Upgrade from v1.4.2

✅❌ - Longhorn Chart - Chris

       Prereq: Set Concurrent Automatic Engine Upgrade Per Node Limit to greater than 0
       Test steps:
       1. Fresh installation
       2. Uninstallation
       3. Upgrade from v1.4.2

