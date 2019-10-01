## Background
1. Some users may fail to re-upgrade Longhorn from v0.5.0 to v0.6.x after rollback succeeds. 
* It's due to [a Helm bug](https://github.com/helm/helm/issues/6031): when a resource should be introduced by the new version already exists in the current cluster (e.g. due to the failure of installing v0.6.0 in the first place), the Helm upgrade will fail.
2. The uninstaller may get triggered during rollback and upgrade, which can cause potential loss of data.
* See [issue#783](https://github.com/longhorn/longhorn/issues/783).

## Instruction
### The instruction is applied only if:
1. Longhorn is rolled back/upgraded from v0.6.x to v0.5.0 or earlier.
* Don't matter if it succeeded or not.
2. Longhorn will be re-upgraded to v0.6.x later

### Step:
The user need to clean up the resources (introduced by failed v0.6.x upgrade process) before re-upgrade:
```
kubectl patch -p '{"metadata":{"finalizers": null}}' crd instancemanagers.longhorn.rancher.io
kubectl delete crd instancemanagers.longhorn.rancher.io
kubectl -n longhorn-system delete cm longhorn-default-setting
```

