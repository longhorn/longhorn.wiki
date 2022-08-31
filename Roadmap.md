## Longhorn v1.4

1. Reclaim/Trim volume space
1. Longhorn system backup & restore
    - Support rollback due to e.g. upgrade failure
    - Support reinstall Longhorn system without deleting data on disk.
1. Replica snapshot rebuilding speedup
   - Rebuild with ahead-of checksum
   - Improve rebuild sensitivity due to intermittent timeout
1. Online volume expansion
1. K8s 1.25 support (PSP replacement) 
1. Data integrity improvement
   - Data integrity improvement based on volume head + snapshots
   - Snapshot ahead-of checksum
   - Bit Rot protection to avoid data degradation based on snapshot-based checksum 
1. Backing image backup & restore
1. Support bundle enhancement
1. RWX support - GA
1. ARM64 support - GA

## Longhorn v1.5

1. SPDK data plane + NVMeOF frontend - Experimental
1. Sharding across different disks across nodes - Experimental
1. S3 support - Experimental
1. Volume Group
   - Application consistent backup and restore
   - Soft/Hard anti-affinity option for the volume group.
1. Data integrity improvement
   - Chunk-based checksum
   - Bit Rot protection to avoid data degradation based on chunk-based checksum 
1. Disk-based replica auto rebalance
1. Local volume for distributed database
1. Cluster Autoscaler - GA

## Longhorn v1.6

1. HA S3 support - GA
1. Sharding across different disks across nodes - GA
1. SPDK data plane + NVMeOF frontend with all feature parities - Experimental
1. Backup & Restore compression strategy/method  
1. Alternative backup target support: Azure blob storage + CIFS
1. New UI

## Longhorn v2.0

1. SPDK data plane + NVMeOF frontend - GA

## Future

1. QoS (depends on SPDK)
1. Sharding across nodes - Experimental
1. Resource optimization for Edge (IM consumption, feature set enable/disable)
1. IPv6
1. Multitenancy
1. Space efficiency - user-driven/triggered only 

# Previous releases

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

## Longhorn v1.2

1. Encryption.
    1. At rest, in transit, and backup.
1. Backing image support
    1. Including upload and create a backing image from a volume.
1. Volume clone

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
