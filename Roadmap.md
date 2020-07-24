Updated at: 07/21/2020

## Longhorn v1.1
1. More improvements on Kubernetes node failure handling.
    1. Implement automatic recovery for the StatefulSets.
1. Automatically remove node when the node removed from Kubernetes.
    1. Users can choose to keep the disk and move it to another node, e.g. for AWS ASG.
    1. Require making Disk the first level CRD object.
1. Rebuild based on existing replica after the node temporarily disconnected.
1. Pause replica rebuild for server maintenance
1. Replica eviction for the nodes/disks.
1. RWX support, via NFS or CIFS
1. Performance metrics, including Prometheus support.
1. Alert and notification
1. CSI snapshotter support
1. Support `Data Locality` option to always keep a replica local to the engine
1. Improvement performance via removing revision counter
1. Expose CRD as API or adopt OpenAPI.
1. Longhorn CLI
1. Experimental release for SPDK frontend

## Longhorn v1.2
1. Performance enhanced frontend using SPDK.
1. Application backup and restore
1. ARM support.

## Future
1. QoS (depends on SPDK)
1. Backup encryption.
1. Volume encryption.
1. Sharding across different disks.
1. Dedicated Longhorn cluster (instead of hyper-converged) support