# Background
1. Some users may fail to re-upgrade Longhorn from v0.5.0 to v0.6.x after rollback succeeds. 
- This is [a Helm bug](https://github.com/helm/helm/issues/6031): When the resource will be introduced by the new version already exists in the current cluster, the Helm upgrade will fail.
2. The uninstaller may somehow get triggered during rollback and upgrade. 
- See [issue#783](https://github.com/longhorn/longhorn/issues/783).

# Instruction
## The instruction is applied only if:
1. Longhorn is rolled back/upgraded from v0.6.x to v0.5.0 or earlier. No matter if it succeeds.
2. Longhorn will be re-upgraded to v0.6.x later

## Step:
Clean up the new resource introduced by v0.6.x before re-upgrade:
```
kubectl patch -p '{"metadata":{"finalizers": null}}' crd instancemanagers.longhorn.rancher.io
kubectl delete crd instancemanagers.longhorn.rancher.io
kubectl -n longhorn-system delete cm longhorn-default-setting
```

