> Issues targeted for this release - [List of Github issues](https://github.com/longhorn/longhorn/issues?q=is%3Aopen+is%3Aissue+milestone%3Av1.5.0)

> Contributor is testing: Chris, Yang, Roger, Khushboo, Ray, James, Jack, Eric

# Testing Version: v1.5.0-rc1

## e2e Pipelines

❌ - Analyze test result of SLES on 1.5.x (AMD) - Roger
> [v1.5.0-rc1](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4008/): 8 failures.
>
> Seven of them were due to flaky tests that are already documented in issue [#5460](https://github.com/longhorn/longhorn/issues/5460#issuecomment-1577914536).
> 
> The remaining issue has been reported in issue [#6089](https://github.com/longhorn/longhorn/issues/6089).

❌ - Analyze test result of SLES on 1.5.x (ARM) - Roger
> [v1.5.0-rc1](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4009/): 7 failures.
>
> Five of them were due to flaky tests that are already documented in issue [#5460](https://github.com/longhorn/longhorn/issues/5460#issuecomment-1584077645).
> 
> The remaining issue has been reported in issue [#6076](https://github.com/longhorn/longhorn/issues/6076) and [#6089](https://github.com/longhorn/longhorn/issues/6089).

✅❌ - Analyze upgrade test result of SLES on 1.5.x (AMD) - Yang

✅❌ - Analyze upgrade test result of SLES on 1.5.x (ARM) - Yang

✅❌ - Analyze two stage test result of SLES on 1.5.x (AMD) 1.3.2 → 1.4.2 → 1.5.0-rc - Chris
> [v1.5.0-rc1](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4050/)

✅❌ - Analyze two stage test result of SLES on 1.5.x (ARM) 1.3.2 → 1.4.2 → 1.5.0-rc - Chris
> [v1.5.0-rc1](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4051//)

### Distro Matrix Support (e2e Pipelines)

✅❌ - SLE Micro 5.3 (AMD & ARM) - Roger
> v1.5.0-rc1 [AMD64](https://ci.longhorn.io/job/public/job/master/job/sle-micro/job/amd64/job/longhorn-tests-sle-micro-amd64/11/): 13 failures.
>
> Eleven of them were due to flaky tests that are already documented in issue [#5460](https://github.com/longhorn/longhorn/issues/5460#issuecomment-1577914536).
> 
> The remaining issue has been reported in issue [#6076](https://github.com/longhorn/longhorn/issues/6076) and [#6089](https://github.com/longhorn/longhorn/issues/6089).

✅❌ - RHEL 9.1 (ARM & ARM) - Yang

✅❌ - CentOS 8.5 (ARM & ARM) - Chris
> v1.5.0-rc1 [AMD64](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4052/), [ARM64](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4053/)

✅❌ - Ubuntu 22.04 (ARM & ARM) - Ray
> v1.5.0-rc1 [AMD](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4049/) , [ARM64]()

✅❌ - Rocky Linux 9 (ARM & ARM) - Eric
> v1.5.0-rc1 [AMD64](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4056/), [ARM64](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4057/)

✅❌ - RHEL/CentOS/Rocky Linux SELinux enabled (ARM & ARM) - https://github.com/longhorn/longhorn/issues/5627
> Wait on https://github.com/longhorn/longhorn-tests/pull/1405/ to proceed.

✅❌ - Oracle Linux  (ARM & ARM) - Chris
> v1.5.0-rc1 [AMD64](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4031/), [ARM64](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4032/)

## Non-e2e Pipelines

✅❌ - Benchmark (compare with 1.4.1) - Yang

✅ - Air-Gap ([manifest](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/3744/), [helm chart](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4028/)) - Chris
> ✅ RC1 

✅ - Vulnerability scanning - Chris
> [v1.5.0-rc1](https://ci.longhorn.io/job/private/job/image-security-scan/1023/) 74 failures

✅❌ - Negative testing
 - Node not ready - Ray
   - Node reboot
     <br><img src=https://github.com/longhorn/longhorn/assets/17548901/32e326a2-5b1d-4b4e-8527-213466681463 width="50%" height="50%"><img src=https://github.com/longhorn/longhorn/assets/17548901/7c5f79d5-58e5-45e9-85d6-a709cdf680f8 width="75%" height="75%"></br>
   - Node Power Off [report files](https://github.com/weizhe0422/upload/tree/master/longhorn/negative_testing/1.5.0-rc1/node_power_off)
     <br><img src=https://github.com/longhorn/longhorn/assets/17548901/9d162c4d-3a61-4173-aa84-80002607e871 width="50%" height="50%"><img src=https://github.com/longhorn/longhorn/assets/17548901/d1fbb5ee-c157-4e71-9948-4b51b3b6e511 width="75%" height="75%"></br>
   - Restart Kublet [report files](https://github.com/weizhe0422/upload/tree/master/longhorn/negative_testing/1.5.0-rc1/restart_kubelet)
     <br><img src=https://github.com/longhorn/longhorn/assets/17548901/f8efde9d-34d8-49be-ac63-ed470fbc02ce width="50%" height="50%"><img src=https://github.com/longhorn/longhorn/assets/17548901/f9bc08bb-ce5d-4b6f-95df-95521b9f02f4 width="50%" height="50%"></br>


## Manual Testing

### **Environment:**

✅❌ - [Test Longhorn Deployment on RKE2 with CIS-1.5 profile](https://longhorn.github.io/longhorn-tests/manual/pre-release/environment/rke2-cis-1.5-profile/) - Eric
> CIS-1.5 is no longer supported in RKE2 (https://github.com/rancher/rke2/pull/3282). As of v1.25, only CIS-1.23 is. Continuing to test with CIS-1.23, then will circle back around.

### **HA:**

✅ - [Replica Rebuilding](https://longhorn.github.io/longhorn-tests/manual/pre-release/ha/replica-rebuilding/) - James
> ✅ RC1 

✅❌ - Entire cluster down - Khushboo

### **Node Down**

✅ - [Node drain and deletion test](https://longhorn.github.io/longhorn-tests/manual/pre-release/node-not-ready/node-down/node-drain-deletion/) - Jack

✅ - [The node the DR volume attached to is rebooted](https://longhorn.github.io/longhorn-tests/manual/pre-release/node-not-ready/node-restart/dr-volume-node-rebooted/) - Roger
> ✅ RC1

### **Resiliency:**

✅ - [Test Longhorn components recovery](https://longhorn.github.io/longhorn-tests/manual/pre-release/resiliency/test-longhorn-component-recovery/) - Jack

### **Stability**

✅ - [Checksum enabled large volume with multiple rebuilding](https://longhorn.github.io/longhorn-tests/manual/pre-release/stability/checksum-enabled-large-volume/) - James
> ✅ RC1 
- Rebuilding needs about 3 minutes and 20 seconds for v1.3.x and 3 minutes for v1.5.0-rc1

✅ - [Uninstallation Checks](https://longhorn.github.io/longhorn-tests/manual/pre-release/uninstallation/uninstallation-checks/) - James
> ✅ RC1 

### **Upgrade:**

✅ - [Test Engine Crash During Live Upgrade](https://longhorn.github.io/longhorn-tests/manual/pre-release/upgrade/engine-crash-during-live-upgrade/) - Jack
> ✅ RC1

✅❌ - [Kubernetes upgrade test](https://longhorn.github.io/longhorn-tests/manual/pre-release/upgrade/kubernetes-upgrade-test/) - Eric

✅❌ - [Longhorn upgrade test](https://longhorn.github.io/longhorn-tests/manual/pre-release/upgrade/longhorn-upgrade-test/) - Yang

✅❌ - [Upgrade Conflict Handling test](https://longhorn.github.io/longhorn-tests/manual/pre-release/upgrade/upgrade-conflict-handling/) - Eric

## Chart Testing

✅❌ - v2.7.x Rancher - Khushboo

       Prereq: Set Concurrent Automatic Engine Upgrade Per Node Limit to 0
       Test steps:
       1. Fresh installation
       2. Uninstallation
       3. Upgrade from v1.4.2

✅ - Longhorn Chart - Chris

       Prereq: Set Concurrent Automatic Engine Upgrade Per Node Limit to greater than 0
       Test steps:
       1. Fresh installation
       2. Uninstallation
       3. Upgrade from v1.4.2
> ✅ RC1
