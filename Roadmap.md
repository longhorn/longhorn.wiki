Updated at: 05/20/2021

## Longhorn v1.2
1. Encryption.
    1. At rest, in transit, and backup.
1. Backing image support
    1. Including upload and create a backing image from a volume.
1. Volume clone

## Longhorn v1.3
1. Backup/restore Longhorn system
1. CSI Snapshot support for Longhorn snapshot
1. Application-consistent backup and restore.
1. Enhanced CPU resource reservation and diagnostic of engine/replica disconnection.
1. Expose CRD as API or adopt OpenAPI.
1. Longhorn CLI
1. Performance enhanced frontend using SPDK (experimental)
1. Application backup and restore

## Future
1. QoS (depends on SPDK)
1. Backup encryption.
1. Volume encryption.
1. Sharding across different disks.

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