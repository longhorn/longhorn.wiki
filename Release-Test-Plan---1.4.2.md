> Issues targeted for this release - [List of Github issues](https://github.com/longhorn/longhorn/issues?q=is%3Aopen+is%3Aissue+milestone%3Av1.4.2)

> QAs: @chriscchien @yangchiu @roger-ryao @khushboo-rancher

## e2e Pipelines

✅❌ - Analyze test result of SLES on 1.4.x (AMD) - @chriscchien 

✅❌ - Analyze test result of SLES on 1.4.x (ARM) - @chriscchien

✅❌ - Analyze upgrade test result of SLES on 1.4.x (AMD) - @yangchiu

✅❌ - Analyze upgrade test result of SLES on 1.4.x (ARM) - @yangchiu

✅❌ - Analyze test result of SLE Micro on 1.4.x (AMD) - @roger-ryao

✅❌ - Analyze test result of SLE Micro on 1.4.x (ARM) - @roger-ryao

✅❌ - Analyze two stage test result of SLES on 1.4.x (AMD) 1.2.6 → 1.3.2 → 1.4.2-rc - @chriscchien

✅❌ - Analyze two stage test result of SLES on 1.4.x (ARM) 1.2.6 → 1.3.2 → 1.4.2-rc - @chriscchien


## Non-e2e Pipelines

✅❌ - Benchmark (compare with 1.4.1) - @yangchiu

✅❌ - Air-Gap (manifest, helm chart, rancher chart) - @roger-ryao

✅❌ - Vulnerability scanning (trivy) - @yangchiu

## Manual Testing

### **HA:**

✅❌ - [Replica Rebuilding](https://longhorn.github.io/longhorn-tests/manual/pre-release/ha/replica-rebuilding/)

✅❌ - [Single replica node down](https://longhorn.github.io/longhorn-tests/manual/pre-release/ha/single-replica-node-down/)

✅❌ - [Engine not deployed on all nodes - case 3](https://longhorn.github.io/longhorn-tests/manual/pre-release/ha/partial-engine-deployment/)

### **Node:**

✅❌ - [Node disconnection test](https://longhorn.github.io/longhorn-tests/manual/pre-release/node/node-disconnection/)

✅❌ - [Node drain and deletion test](https://longhorn.github.io/longhorn-tests/manual/pre-release/node/node-drain-deletion/)

✅❌ - [Physical node down](https://longhorn.github.io/longhorn-tests/manual/pre-release/node/physical-node-down/)

✅❌ - [Consolidated node disruption Test](https://github.com/roger-ryao/longhorn-tests/commit/f7d70934bdc7ee7343574577bf878b81b6c53765)

✅❌ - Entire cluster down

### **Resiliency:**

✅❌ - [Test Longhorn components recovery](https://longhorn.github.io/longhorn-tests/manual/pre-release/resiliency/test-longhorn-component-recovery/)

✅❌ - [Uninstallation Checks](https://longhorn.github.io/longhorn-tests/manual/pre-release/uninstallation/uninstallation-checks/)

### **Upgrade:**

✅❌ - [Test Engine Crash During Live Upgrade](https://longhorn.github.io/longhorn-tests/manual/pre-release/upgrade/auto-upgrade-engine/)

✅❌ - [Kubernetes upgrade test](https://longhorn.github.io/longhorn-tests/manual/pre-release/upgrade/kubernetes-upgrade-test/)

✅❌ - [Longhorn upgrade test](https://longhorn.github.io/longhorn-tests/manual/pre-release/upgrade/longhorn-upgrade-test/)

## Chart Testing

✅❌ - v2.6.x Rancher - @chriscchien

       Prereq: Set Concurrent Automatic Engine Upgrade Per Node Limit to greater than 0
       Test steps:
       1. Fresh installation
       2. Uninstallation
       3. Upgrade from v1.3.3
       4. Upgrade from v1.4.1

✅❌ - v2.7.x Rancher - @yangchiu

       Prereq: Set Concurrent Automatic Engine Upgrade Per Node Limit to 0
       Test steps:
       1. Fresh installation
       2. Uninstallation
       3. Upgrade from v1.3.3
       4. Upgrade from v1.4.1

✅❌ - Longhorn Chart - @roger-ryao

       Prereq: Set Concurrent Automatic Engine Upgrade Per Node Limit to greater than 0
       Test steps:
       1. Fresh installation
       2. Uninstallation
       3. Upgrade from v1.3.3
       4. Upgrade from v1.4.1
