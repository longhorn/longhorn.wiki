## Highlights:
1. [NFS on Longhorn for RWX Access Mode (experimental)](https://github.com/longhorn/longhorn/issues/1183). 
1. Improved Air Gap Environment Support. There are a few issues related to the enhancement.
    1. [Remove the air gap image name length limitation](https://github.com/longhorn/longhorn/issues/1323).
    1. [Change the default image pull policy from `Always` to `IfNotPresent`](https://github.com/longhorn/longhorn/issues/1491)
    1. [Aggregate the necessary Docker images](https://github.com/longhorn/longhorn/issues/1419)
1. [Allow backup of detached volume](https://github.com/longhorn/longhorn/issues/1509)
1. [Support PriorityClass for Longhorn deployment](https://github.com/longhorn/longhorn/issues/1487)
1. [Support rebuilding during restore](https://github.com/longhorn/longhorn/issues/1279)
1. [Add Longhorn into Helm Hub](https://github.com/longhorn/longhorn/issues/1043)

## Upgrade:
Live upgrade from v1.0.0 to v1.0.1 is supported.