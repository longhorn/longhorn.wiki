## Highlights:
1. [NFS on Longhorn for RWX Access Mode (experimental)](https://github.com/longhorn/longhorn/issues/1183). 
1. Improved Air Gap Environment Support. There are a few issues related to the enhancement.
    1. [Remove the air gap image name length limitation](https://github.com/longhorn/longhorn/issues/1323).
    1. [Change the default image pull policy from `Always` to `IfNotPresent`](https://github.com/longhorn/longhorn/issues/1491)
    1. [Aggregate the necessary Docker images](https://github.com/longhorn/longhorn/issues/1419)
    1. [HTTP/HTTPS_PROXY support for S3 backupstore](https://github.com/longhorn/longhorn/issues/1540)
    1. [Virtual Hosted Style S3 bucket support](https://github.com/longhorn/longhorn/issues/1552)
1. [Support PriorityClass for Longhorn deployment](https://github.com/longhorn/longhorn/issues/1487)
1. [Make Longhorn Helm Chart directly available through Helm repo](https://github.com/longhorn/longhorn/issues/1043)

## Upgrade:
Live upgrade from v1.0.0 to v1.0.1 is supported.