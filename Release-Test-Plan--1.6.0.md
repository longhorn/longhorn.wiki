Issues targeted for this release - [List of Github issues](https://github.com/longhorn/longhorn/issues?q=is%3Aopen+is%3Aissue+milestone%3Av1.6.0)

Contributor is testing: Chris, Yang, Roger, Khushboo

# Testing Version: v1.6.0 - rc

**Test plan is being done and tracked on QASE, below is the Link to access the live report**

### Test report - https://app.qase.io/public/report/ef9aaf20bdec26a331213d9e0bf2f3b45eff1b0f#test-cases

<br/>
<br/>

**Below is the summary of test cases execution:**

|Title                                                                                                                                |suite                           |Assignee   |Comment|
|-------------------------------------------------------------------------------------------------------------------------------------|--------------------------------|-----------|-------|
|Benchmark Testing                                                                                                                    |Performance                |Yang Chiu  |       |
|Upgrade performance testing                                                                                                                   |Performance                |Yang Chiu  |       |
|"[#1404](https://github.com/longhorn/longhorn/issues/1404) test backup functionality on google cloud and other s3 interop providers."|Backup and Restore              |Roger Yao  |       |
|Storage Network Test                                                                                                                 |Basic Operations                |Yang Chiu  |       |
|Cluster using customize kubelet root directory                                                                                       |Environment                     |Roger Yao  |       |
|Test Longhorn deployment on RKE2 v1.25+ with CIS-1.23 profile                                                                        |Environment                     |Chris Chien|       |
|HA Volume Migration                                                                                                                  |HA                              |Chris Chien|       |
|Node disconnection test                                                                                                              |node-disconnection              |Chris Chien|       |
|PVC provisioning with insufficient storage                                                                                           |Resiliency                      |Roger Yao  |       |
|Test Longhorn components recovery                                                                                                    |Resiliency                      |Roger Yao  |       |
|Uninstallation Checks                                                                                                                |Uninstallation                  |Yang Chiu  |       |
|Test Engine Crash During Live Upgrade                                                                                                |Upgrade                         |Yang Chiu  |       |
|Kubernetes upgrade test                                                                                                              |Upgrade                         |Chris Chien|       |
|Longhorn Upgrade test                                                                                                                |Upgrade                         |Roger Yao  |       |
|Test Node Drain Policy Setting                                                                                                       |Upgrade                         |Roger Yao  |       |
|Test system upgrade with a new storage class being default                                                                           |Upgrade                         |Chris Chien|       |
|Drain using Rancher UI                                                                                                               |Rancher Integration             |Chris Chien|       |
|Upgrade Kubernetes using Rancher UI                                                                                                  |Rancher Integration             |Chris Chien|       |
|E2E on SLES (AMD) - Master                                                                                                           |Automation                      |Yang Chiu  |       |
|E2E on SLES (ARM) - Master                                                                                                           |Automation                      |Yang Chiu  |       |
|Upgrade Test + E2E on SLES (AMD) - Master                                                                                            |Automation                      |Yang Chiu  |       |
|Upgrade Test + E2E on SLES (ARM) - Master                                                                                            |Automation                      |Yang Chiu  |       |
|2 Stage upgrade Test + E2E on SLES (AMD) - Master                                                                                    |Automation                      |Roger Yao  |       |
|2 Stage upgrade Test + E2E on SLES (ARM) - Master                                                                                    |Automation                      |Roger Yao  |       |
|E2E on SLE-Micro (AMD & ARM)                                                                                                         |Automation                      |Chris Chien|       |
|E2E on Ubuntu (AMD & ARM)                                                                                                            |Automation                      |Roger Yao  |       |
|E2E on RHEL (AMD & ARM)                                                                                                              |Automation                      |Chris Chien|       |
|E2E on Rocky Linux (AMD & ARM)                                                                                                       |Automation                      |Chris Chien|       |
|E2E on Oracle (AMD)                                                                                                                  |Automation                      |Roger Yao  |       |
|Air Gap - (Manifest & Helm Chart)                                                                                                    |Automation                      |Roger Yao  |       |
|Venerability Scanning                                                                                                                |Automation                      |Yang Chiu  |       |
|Restart Cluster While Workload Heavy Writing                                                                                         |cluster_restart                 |Yang Chiu  |       |
|Reboot Volume Node While Heavy Writing And Recurring Jobs Exist                                                                      |heavy_writing_and_recurring_jobs|Yang Chiu  |       |
|Reboot Replica Node While Heavy Writing And Recurring Jobs Exist                                                                     |heavy_writing_and_recurring_jobs|Yang Chiu  |       |
|Restart Volume Node Kubelet While Workload Heavy Writing                                                                             |kubelet_restart                 |Yang Chiu  |       |
|Stop Volume Node Kubelet For More Than Pod Eviction Timeout While Workload Heavy Writing                                             |kubelet_restart                 |Yang Chiu  |       |
|Reboot Node One By One While Workload Heavy Writing                                                                                  |node_reboot                     |Yang Chiu  |       |
|Power Off Node One By Once For More Than Pod Eviction Timeout While Workload Heavy Writing                                           |node_reboot                     |Yang Chiu  |       |
|Reboot All Worker Nodes While Workload Heavy Writing                                                                                 |node_reboot                     |Yang Chiu  |       |
|Power Off All Worker Nodes For More Than Pod Eviction Timeout While Workload Heavy Writing                                           |node_reboot                     |Yang Chiu  |       |
|Reboot Volume Node While Workload Heavy Writing                                                                                      |node_reboot                     |Yang Chiu  |       |
|Power Off Volume Node For More Than Pod Eviction Timeout While Workload Heavy Writing                                                |node_reboot                     |Yang Chiu  |       |
|Reboot Volume Node While Replica Rebuilding                                                                                          |replica_rebuilding              |Yang Chiu  |       |
|Reboot Replica Node While Replica Rebuilding                                                                                         |replica_rebuilding              |Yang Chiu  |       |
|Delete Replica While Replica Rebuilding                                                                                              |replica_resiliency_test         |Yang Chiu  |       |
|Stress Volume Node CPU When Replica Is Rebuilding                                                                                    |stress_cpu                      |Yang Chiu  |       |
|Stress Volume Node CPU When Volume Is Detaching and Attaching                                                                        |stress_cpu                      |Yang Chiu  |       |
|Stress Volume Node CPU When Volume Is Online Expanding                                                                               |stress_cpu                      |Yang Chiu  |       |
|Stress Volume Node CPU When Volume Is Offline Expanding                                                                              |stress_cpu                      |Yang Chiu  |       |
|Stress Volume Node Memory When Replica Is Rebuilding                                                                                 |stress_memory                   |Yang Chiu  |       |
|Stress Volume Node Memory When Volume Is Detaching and Attaching                                                                     |stress_memory                   |Yang Chiu  |       |
|Stress Volume Node Memory When Volume Is Online Expanding                                                                            |stress_memory                   |Yang Chiu  |       |
|Stress Volume Node Memory When Volume Is Offline Expanding                                                                           |stress_memory                   |Yang Chiu  |       |
|E2E on AKS                                                                                                                           |Managed K8s                     |Roger Yao  |       |
|E2E on EKS                                                                                                                           |Managed K8s                     |Chris Chien|       |
|E2E on GKE                                                                                                                           |Managed K8s                     |Roger Yao  |       |
