# Background
Due to a blocking bug, some users failed to upgrade the Longhorn `v0.6.0`: https://github.com/longhorn/longhorn/issues/754

Then they tried to roll back to `v0.5.0` via Rancher UI. But unfortunately one more bug was trigged and users got stuck in that rollback failure state:
https://github.com/longhorn/longhorn/issues/755

Now we will introduce this workaround to help users recover from a rollback failed longhorn system app.

# Workaround 
## In which condition users can use this workaround
1. The longhorn system app is getting stuck in upgrade/rollback.
2. The error message 
```
Failed to install app longhorn-system. Error: UPGRADE FAILED: timed out waiting for the condition
```
or 
```
Failed to install app longhorn-system. Error: UPGRADE FAILED: transport is closing
``` 
occurs on the app detail page.

## Steps
### 1. Delete all workloads 
Delete all workloads of longhorn system on the app detail page, including `longhorn-driver-deployer`, `longhorn-manager`, `longhorn-post-upgrade`, and `longhorn-ui`.

(This step is to avoid the following upgrade getting stuck. This deletion is safe for longhorn system as long as we don’t delete the CRD objects and old engine/replica pods.)
 
If you prefer `kubectl` commands rather than Rancher UI, you can use 
```
kubectl -n longhorn-system delete daemonset longhorn-manager
kubectl -n longhorn-system delete deployment longhorn-driver-deployer longhorn-ui
kubectl -n longhorn-system delete job longhorn-post-upgrade
``` 
to clean up workloads.

### 2. Delete release histories of Helm
Delete all ConfigMaps named `longhorn-system.v<version number>` in namespace `longhorn-system`. e.g. `longhorn-system.v2`. 
(They are release histories of longhorn system.) 
These ConfigMaps can be deleted via Rancher UI or `kubectl` commands. 

If you prefer `kubectl` commands rather than Rancher UI, you can use 
```
kubectl -n longhorn-system get cm
kubectl -n longhorn-system delete cm <the ConfigMap standing for release histories>
```
to find out then delete all related ConfigMaps.

### 3. Upgrade to the newest version
Use the Rancher app page to upgrade to `v0.6.1`. 
(Since there is no release history now, Helm will apply `install` rather than `upgrade` to avoid the panic caused by force upgrade function.)

### 4. Check the image version
Check the image version of longhorn system workloads. If it’s incorrect, back to step 1 and redo the whole workaround steps. 
(The incorrect image version means Helm somehow messes up the current release. Then we need to delete those workloads and the related release history to let Helm reinstall the whole app.)


# Steps to reproduce this issue:
## Environment & Configuration
1. Rancher version `v2.2.7`
2. Kubernetes version `v1.13.9`
3. One Kubernetes Cluster with 3 nodes

## Steps
1. Set Chart repo URL to `https://github.com/shuo-wu/charts.git` with branch `dev` as a test chart. Please refresh the chart before reproducing it.

2. Use `kubectl apply -f https://raw.githubusercontent.com/shuo-wu/longhorn/test/deploy/pv-test.yaml` to create the environment for triggering the bug later.

3. Launch Longhorn `v0.5.0` from the catalog and wait for it to become `active`.

4. Upgrade to `v0.6.0`(which is the faulted version in this chart). Wait until error message `Failed to install app longhorn-system. Error: UPGRADE FAILED: timed out waiting for the condition` occurs on the app detail page(typically 5~10 minutes).

5. Try to roll back to the previous revision (v0.5.0). The error message `Failed to install app longhorn-system. Error: UPGRADE FAILED: transport is closing` occurs and we cannot upgrade or rollback in this step.