Longhorn v0.6.0 is an alpha-quality release.

Longhorn v0.6.0 is a major release with multiple high-impact features. We had made a major architecture change in v0.6.0 and won't be able to support live upgrade from v0.5.0. The [offline upgrade](https://github.com/longhorn/longhorn/blob/master/docs/upgrade.md#offline-upgrade) from v0.5.0 is supported.

Highlights:
1. Speed up volume attaching/detaching process by 50% or more. Longhorn will create an `Instance Manager` on each node to manage Longhorn Engine processes. No more `one Pod per Engine/Replica`. Now the setting `GuaranteedEngineCPU` will apply to the `Instance Manager` Pod instead.
1. [Storage Tag support](https://github.com/longhorn/longhorn/issues/311). Now the user can specify which disk/node they want the volume to scheduled in by using the tag e.g. `hdd`, `ssd`.
1. [Hard affinity support](https://github.com/longhorn/longhorn/issues/586). Now the user can stop Longhorn from using the same node for rebuilding the replica even there is no other node available.
1. [Support taint toleration](https://github.com/longhorn/longhorn/issues/584). Now the user can dedicate certain nodes for Longhorn components and avoid putting other workloads on it using Kubernetes taint. 
1. [Support labels for backups](https://github.com/longhorn/longhorn/issues/563). Now the user can specify labels for certain backups. It works for scheduled backups as well. And Longhorn will automatically tag backup if the volume was used for a running workload.
1. [Support only create default disk on certain labeled nodes](https://github.com/longhorn/longhorn/issues/583). Now the user can configure Longhorn to create the default data path only for the certain nodes with the label `node.longhorn.io/create-default-disk=true`, so Longhorn will not automatically use all the newly added nodes.
1. [Support set default data path for storing data](https://github.com/longhorn/longhorn/issues/582). Now the default path for storing data when adding a new node is customizable.
1. [Customizable setting when installing Longhorn](https://github.com/longhorn/longhorn/issues/623). Now Longhorn settings can be configured as a part of the installation.
1. [Automatically attach DR and newly restored volumes](https://github.com/longhorn/longhorn/issues/602). Now it's no longer necessary to manually attach the volume to trigger the restoration process.
1. [Support Pod Security Policy](https://github.com/longhorn/longhorn/issues/603).
1. UI now shows the progress for [backup](https://github.com/longhorn/longhorn/issues/45), [restore](https://github.com/longhorn/longhorn/issues/49) and [snapshot deleting](https://github.com/longhorn/longhorn/issues/665).

See all the issues got resolved in v0.6.0 [here](https://github.com/longhorn/longhorn/milestone/8).

Note:
1. The base image feature was removed in v0.6.0. If you're using the feature, do not upgrade to v0.6.0.
2. Make sure to follow the [offline upgrade](https://github.com/longhorn/longhorn/blob/master/docs/upgrade.md#offline-upgrade) process for upgrade.