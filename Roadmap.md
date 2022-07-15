Updated at: 09/07/2021

## Longhorn v1.3

1. CSI Snapshot support for Longhorn snapshot
1. Kubernetes native API support w/ Admission and Conversion Webhooks
1. Storage network
1. Backing image download
1. Secured communication (mTLS) among control/data plane components
1. Upgrade path enhancement
1. Resource-efficient snapshot purge
1. Public Cloud managed Kubernetes Cluster support
1. s390x support (experimental)

## Longhorn v1.4

1. Reclaim/Trim volume space
1. Longhorn system backup & restore
    1. Support rollback due to e.g. upgrade failure
    1. Support reinstall Longhorn system without deleting data on disk.
1. Speed up snapshot rebuilding
1. Online volume expansion
1. HA NFS - RWX
1. Volume group
    1. Application consistent backup and restore
    1. Soft/Hard anti-affinity option for the volume group.
1. Performance enhanced frontend using SPDK (preview)
1. Graduate ARM64 support

## Longhorn v1.5

1. Sharding across different disks across nodes.
1. HA S3 support

## Future

1. QoS (depends on SPDK)

# Previous releases

## Longhorn v1.1

1. More improvements to Kubernetes node failure handling.
    1. Implement automatic recovery for the StatefulSets.
1. Automatically remove node when the node removed from Kubernetes.
1. Support moving the disk to another node automatically, e.g. for AWS ASG.
1. Rebuild based on existing replica after the node temporarily disconnected.
1. Pause replica rebuild for server maintenance
1. Replica eviction for the nodes/disks.
1. Native RWX support, via NFS
1. Performance metrics, including Prometheus support.
1. Alert and notification
1. CSI snapshotter support
1. Support `Data Locality` option to always keep a replica local to the engine
1. Improvement performance via removing revision counter
1. ARM support (experimental).

## Longhorn v1.2

1. Encryption.
    1. At rest, in transit, and backup.
1. Backing image support
    1. Including upload and create a backing image from a volume.
1. Volume clone