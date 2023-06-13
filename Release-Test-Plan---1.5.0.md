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
> [v1.5.0-rc1](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4050/): 14 failures.
> Most of them were known issue already documented in issue [#5460](https://github.com/longhorn/longhorn/issues/5460#issuecomment-1577914536).
>
> Below need verify - Ongoing
>   - test_rebuild_with_inc_restoration
>   - test_engine_image_not_fully_deployed_perform_engine_upgrade
>   - test_recovery_from_im_deletion
>   - test_snapshot_hash_detect_corruption_in_global_enabled_mode

✅❌ - Analyze two stage test result of SLES on 1.5.x (ARM) 1.3.2 → 1.4.2 → 1.5.0-rc - Chris
> [v1.5.0-rc1](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4051//): 13 failures.

> Most of them were known issue already documented in issue [#5460](https://github.com/longhorn/longhorn/issues/5460#issuecomment-1577914536).
>
> Below need verify - Ongoing
>   - test_engine_image_not_fully_deployed_perform_dr_restoring_expanding_volume
>   - test_migration.test_migration_with_restore_volume
>   - test_settings.test_setting_concurrent_volume_backup_restore_limit
>   - test_snapshot.test_snapshot_hash_detect_corruption_in_global_enabled_mode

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
> v1.5.0-rc1 
> - ✅ [AMD64](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4049/)
>   - 3 failures
>     - [tests.test_ha.test_inc_restoration_with_multiple_rebuild_and_expansion[s3]](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4049/testReport/junit/tests/test_ha/test_inc_restoration_with_multiple_rebuild_and_expansion_s3_/)
>     - [tests.test_ha.test_dr_volume_with_restore_command_error[s3]](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4049/testReport/junit/tests/test_ha/test_dr_volume_with_restore_command_error_s3_/)
>     - [tests.test_orphan.test_orphaned_dirs_in_duplicated_disks](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4049/testReport/junit/tests/test_orphan/test_orphaned_dirs_in_duplicated_disks/)
>   - After rerunning, all three failed cases can pass successfully 
>     ![image](https://github.com/longhorn/longhorn/assets/17548901/d7a1d72a-c33f-46db-a64d-96606fc7235f)
> - [ARM64](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4065/)
>   - under running

✅❌ - Rocky Linux 9 (AMD & ARM) - Eric
> v1.5.0-rc1 [AMD64](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4056/), [ARM64](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4057/)  
> Many errors in AMD64  
> [tests.test_backing_image.test_snapshot_with_backing_image](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4056/testReport/junit/tests/test_backing_image/test_snapshot_with_backing_image/)  
> [tests.test_basic.test_restore_basic[s3]](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4056/testReport/junit/tests/test_basic/test_restore_basic_s3_/)  
> [tests.test_ha.test_rebuild_with_restoration[s3]](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4056/testReport/junit/tests/test_ha/test_rebuild_with_restoration_s3_/)  
> [tests.test_ha.test_rebuild_with_restoration[nfs]](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4056/testReport/junit/tests/test_ha/test_rebuild_with_restoration_nfs_/)  
> [tests.test_ha.test_single_replica_restore_failure[s3]](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4056/testReport/junit/tests/test_ha/test_single_replica_restore_failure_s3_/)  
> [tests.test_ha.test_single_replica_restore_failure[nfs]](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4056/testReport/junit/tests/test_ha/test_single_replica_restore_failure_nfs_/)  
> [tests.test_ha.test_dr_volume_with_restore_command_error[s3]](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4056/testReport/junit/tests/test_ha/test_dr_volume_with_restore_command_error_s3_/)  
> [tests.test_ha.test_dr_volume_with_restore_command_error[nfs]](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4056/testReport/junit/tests/test_ha/test_dr_volume_with_restore_command_error_nfs_/)  
> [tests.test_kubernetes.test_kubernetes_status](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4056/testReport/junit/tests/test_kubernetes/test_kubernetes_status/)  
> [tests.test_kubernetes.test_backup_kubernetes_status[s3]](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4056/testReport/junit/tests/test_kubernetes/test_backup_kubernetes_status_s3_/)  
> [tests.test_kubernetes.test_backup_kubernetes_status[nfs]](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4056/testReport/junit/tests/test_kubernetes/test_backup_kubernetes_status_nfs_/)  
> [tests.test_migration.test_migration_confirm](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4056/testReport/junit/tests/test_migration/test_migration_confirm/)  
> [tests.test_recurring_job.test_recurring_jobs_when_volume_detached_unexpectedly[s3]](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4056/testReport/junit/tests/test_recurring_job/test_recurring_jobs_when_volume_detached_unexpectedly_s3_/)  
> [tests.test_recurring_job.test_recurring_job_restored_from_backup_target[nfs]](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4056/testReport/junit/tests/test_recurring_job/test_recurring_job_restored_from_backup_target_nfs_/)  
> [tests.test_settings.test_setting_concurrent_volume_backup_restore_limit[nfs]](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4056/testReport/junit/tests/test_settings/test_setting_concurrent_volume_backup_restore_limit_nfs_/)  
> [tests.test_ha.test_inc_restoration_with_multiple_rebuild_and_expansion[s3]](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4056/testReport/junit/tests/test_ha/test_inc_restoration_with_multiple_rebuild_and_expansion_s3_/)  
> [tests.test_ha.test_inc_restoration_with_multiple_rebuild_and_expansion[nfs]](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4056/testReport/junit/tests/test_ha/test_inc_restoration_with_multiple_rebuild_and_expansion_nfs_/)  
> Many errors in ARM  
> [tests.test_ha.test_autosalvage_with_data_locality_enabled](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4057/testReport/junit/tests/test_ha/test_autosalvage_with_data_locality_enabled/)  
> [tests.test_recurring_job.test_recurring_job[s3]](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4057/testReport/junit/tests/test_recurring_job/test_recurring_job_s3_/)  
> [tests.test_recurring_job.test_recurring_job[nfs]](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4057/testReport/junit/tests/test_recurring_job/test_recurring_job_nfs_/)  
> [tests.test_recurring_job.test_recurring_jobs_when_volume_detached_unexpectedly[nfs]](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4057/testReport/junit/tests/test_recurring_job/test_recurring_jobs_when_volume_detached_unexpectedly_nfs_/)
> [tests.test_ha.test_rebuild_with_restoration[s3]](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4057/testReport/junit/tests/test_ha/test_rebuild_with_restoration_s3_/)  
> [tests.test_ha.test_rebuild_with_restoration[nfs]](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4057/testReport/junit/tests/test_ha/test_rebuild_with_restoration_nfs_/)  
> [tests.test_ha.test_single_replica_restore_failure[s3]](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4057/testReport/junit/tests/test_ha/test_single_replica_restore_failure_s3_/)  
> [tests.test_ha.test_single_replica_restore_failure[nfs]](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4057/testReport/junit/tests/test_ha/test_single_replica_restore_failure_nfs_/)  
> [tests.test_ha.test_dr_volume_with_restore_command_error[nfs]](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4057/testReport/junit/tests/test_ha/test_dr_volume_with_restore_command_error_nfs_/)  
> [tests.test_kubernetes.test_kubernetes_status](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4057/testReport/junit/tests/test_kubernetes/test_kubernetes_status/)  
> [tests.test_kubernetes.test_backup_kubernetes_status[s3]](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4057/testReport/junit/tests/test_kubernetes/test_backup_kubernetes_status_s3_/)  
> [tests.test_kubernetes.test_backup_kubernetes_status[nfs]](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4057/testReport/junit/tests/test_kubernetes/test_backup_kubernetes_status_nfs_/)  
> [tests.test_recurring_job.test_recurring_job_restored_from_backup_target[nfs]](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4057/testReport/junit/tests/test_recurring_job/test_recurring_job_restored_from_backup_target_nfs_/)  
> Looks like something is going badly with backup/restore functionality in this environment. Retesting to eliminate flakes and investigating.

❌ - RHEL/CentOS/Rocky Linux SELinux enabled (ARM & ARM) - https://github.com/longhorn/longhorn/issues/5627
> [All tests are failing with ERROR.](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/) Likely caused by https://github.com/longhorn/longhorn/issues/6108.

✅❌ - Oracle Linux  (ARM & ARM) - Chris
> v1.5.0-rc1 [AMD64](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4031/), [ARM64](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4032/)

## Non-e2e Pipelines

✅❌ - Benchmark (compare with 1.4.2) - Yang

✅ - Air-Gap ([manifest](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/3744/), [helm chart](https://ci.longhorn.io/job/private/job/longhorn-tests-regression/4028/)) - Chris
> ✅ RC1 

✅ - Vulnerability scanning - Chris
> [v1.5.0-rc1](https://ci.longhorn.io/job/private/job/image-security-scan/1023/) 74 failures

✅ - Negative testing
 - Node not ready - Ray
   - Node reboot
     <br><img src=https://github.com/longhorn/longhorn/assets/17548901/32e326a2-5b1d-4b4e-8527-213466681463 width="50%" height="50%"><img src=https://github.com/longhorn/longhorn/assets/17548901/7c5f79d5-58e5-45e9-85d6-a709cdf680f8 width="75%" height="75%"></br>
   - Node Power Off [report files](https://github.com/weizhe0422/upload/tree/master/longhorn/negative_testing/1.5.0-rc1/node_power_off)
     <br><img src=https://github.com/longhorn/longhorn/assets/17548901/9d162c4d-3a61-4173-aa84-80002607e871 width="50%" height="50%"><img src=https://github.com/longhorn/longhorn/assets/17548901/d1fbb5ee-c157-4e71-9948-4b51b3b6e511 width="75%" height="75%"></br>
   - Restart Kublet [report files](https://github.com/weizhe0422/upload/tree/master/longhorn/negative_testing/1.5.0-rc1/restart_kubelet)
     <br><img src=https://github.com/longhorn/longhorn/assets/17548901/f8efde9d-34d8-49be-ac63-ed470fbc02ce width="50%" height="50%"><img src=https://github.com/longhorn/longhorn/assets/17548901/f9bc08bb-ce5d-4b6f-95df-95521b9f02f4 width="50%" height="50%"></br>


## Manual Testing

### **Environment:**

❌ - [Test Longhorn deployment on RKE2 v1.24- with CIS-1.6 profile](https://github.com/ejweber/longhorn-tests/blob/6092-rework-manual-cis-tests/docs/content/manual/pre-release/environment/rke2-cis-1.6-profile.md) - Eric
> Test fails in the `kubectl` case at step 12. `longhorn-uninstall-rm58r` uses the `global-restricted-psp` which disallows containers that run as root. We clearly intend it to use the `longhorn-uninstall-psp`. This looks very similar to the failure in a PR for the original issue. That PR originally targeted the Helm case and was only merged into v1.1.1 specifically, so this is all a bit confusing. Work around and uninstall by adding the securityContext from that PR to the job in `uninstall.yaml` (forces the uninstall pod to use `longhorn-uninstall-psp` instead.

```
> kubectl get -n longhorn-system pod
...
longhorn-uninstall-rm58r                            0/1     CreateContainerConfigError   0          11s

> kubectl describe -n longhorn-system pod longhorn-uninstall-rm58r
Name:         longhorn-uninstall-rm58r
Namespace:    longhorn-system
Priority:     0
Node:         eweber-cis-test-rocky-02/142.93.197.135
Start Time:   Fri, 09 Jun 2023 20:47:01 +0000
Labels:       controller-uid=bef88e5d-019c-401f-8f9d-44e5aec282cf
              job-name=longhorn-uninstall
Annotations:  cni.projectcalico.org/containerID: 90eb1dc91a570495c85223db56a075390a470ca0ca98a109f02783e5b616f7e0
              cni.projectcalico.org/podIP: 10.42.1.49/32
              cni.projectcalico.org/podIPs: 10.42.1.49/32
              kubernetes.io/psp: global-restricted-psp
Status:       Pending
IP:           10.42.1.49
IPs:
  IP:           10.42.1.49
Controlled By:  Job/longhorn-uninstall
Containers:
  longhorn-uninstall:
    Container ID:
    Image:         longhornio/longhorn-manager:v1.5.0-rc1
    Image ID:
    Port:          <none>
    Host Port:     <none>
    Command:
      longhorn-manager
      uninstall
      --force
    State:          Waiting
      Reason:       CreateContainerConfigError
    Ready:          False
    Restart Count:  0
    Environment:
      LONGHORN_NAMESPACE:  longhorn-system
    Mounts:
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-k87m8 (ro)
Conditions:
  Type              Status
  Initialized       True
  Ready             False
  ContainersReady   False
  PodScheduled      True
Volumes:
  kube-api-access-k87m8:
    Type:                    Projected (a volume that contains injected data from multiple sources)
    TokenExpirationSeconds:  3607
    ConfigMapName:           kube-root-ca.crt
    ConfigMapOptional:       <nil>
    DownwardAPI:             true
QoS Class:                   BestEffort
Node-Selectors:              <none>
Tolerations:                 node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
                             node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Events:
  Type     Reason     Age                From               Message
  ----     ------     ----               ----               -------
  Normal   Scheduled  27s                default-scheduler  Successfully assigned longhorn-system/longhorn-uninstall-rm58r to eweber-cis-test-rocky-02
  Normal   Pulled     14s (x4 over 27s)  kubelet            Container image "longhornio/longhorn-manager:v1.5.0-rc1" already present on machine
  Warning  Failed     14s (x4 over 27s)  kubelet            Error: container has runAsNonRoot and image will run as root (pod: "longhorn-uninstall-rm58r_longhorn-system(3efe856d-cda4-4444-833d-ca68e3ad2d5e)", container: longhorn-uninstall)
```

✅ - [Test Longhorn deployment on RKE2 v1.25+ with CIS-1.23 profile](https://github.com/ejweber/longhorn-tests/blob/6092-rework-manual-cis-tests/docs/content/manual/pre-release/environment/rke2-cis-1.23-profile.md) - Eric

### **HA:**

✅ - [Replica Rebuilding](https://longhorn.github.io/longhorn-tests/manual/pre-release/ha/replica-rebuilding/) - James
> ✅ RC1 

✅ - Entire cluster down - Khushboo
> ✅ RC1 - 
>   1. All the nodes including etcd/control plane were power cycled and brought back after 1 hour - PASSED
>   2. All the nodes rebooted together - PASSED

### **Node Down**

✅ - [Node drain and deletion test](https://longhorn.github.io/longhorn-tests/manual/pre-release/node-not-ready/node-down/node-drain-deletion/) - Jack
> ✅ RC1 

✅ - [The node the DR volume attached to is rebooted](https://longhorn.github.io/longhorn-tests/manual/pre-release/node-not-ready/node-restart/dr-volume-node-rebooted/) - Roger
> ✅ RC1

### **Resiliency:**

✅ - [Test Longhorn components recovery](https://longhorn.github.io/longhorn-tests/manual/pre-release/resiliency/test-longhorn-component-recovery/) - Jack
> ✅ RC1

### **Stability**

✅ - [Checksum enabled large volume with multiple rebuilding](https://longhorn.github.io/longhorn-tests/manual/pre-release/stability/checksum-enabled-large-volume/) - James
> ✅ RC1 
- Rebuilding needs about 3 minutes and 20 seconds for v1.3.x and 3 minutes for v1.5.0-rc1

✅ - [Uninstallation Checks](https://longhorn.github.io/longhorn-tests/manual/pre-release/uninstallation/uninstallation-checks/) - James
> ✅ RC1 

### **Upgrade:**

✅ - [Test Engine Crash During Live Upgrade](https://longhorn.github.io/longhorn-tests/manual/pre-release/upgrade/engine-crash-during-live-upgrade/) - Jack
> ✅ RC1

✅ - [Kubernetes upgrade test](https://longhorn.github.io/longhorn-tests/manual/pre-release/upgrade/kubernetes-upgrade-test/) - James
> ✅ RC1
- Upgrade k8s/k3s cluster from 1.26.5 to 1.27.2 with and w/o drain nodes, os: ubuntu2204, underlying Infrastructure: KVM

✅ - [Longhorn upgrade test](https://longhorn.github.io/longhorn-tests/manual/pre-release/upgrade/longhorn-upgrade-test/) - Yang

> ✅ RC1 Upgrade from v1.4.2 to v1.5.0-rc1

✅ - [Upgrade Conflict Handling test](https://longhorn.github.io/longhorn-tests/manual/pre-release/upgrade/upgrade-conflict-handling/) - Jack
> ✅ RC1 Upgrade from v1.4.2 to v1.5.0-rc1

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
