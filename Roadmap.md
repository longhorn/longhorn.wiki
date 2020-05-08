Updated at: 05/04/2020


## Longhorn v1.0
1. Improve Kubernetes node failure handling for deployment pods on the down node (context: https://longhorn.io/docs/0.8.0/users-guide/node-failure/)
1. Add customized trusted CA support for S3
1. Pause replica rebuild for server maintenance

## Longhorn v1.1
1. More improvements on Kubernetes node failure handling.
1. Automatically remove node when the node removed from Kubernetes.
    1. Users can choose to keep the disk and move it to another node, e.g. for AWS ASG.
    1. Require making Disk the first level CRD object.
1. Rebuild based on existing replica after the node temporarily disconnected.
1. Replica eviction for the nodes to be removed.
1. Improvement performance via removing revision counter
1. Data locality

## Longhorn v1.2
1. Application backup and restore
1. Performance enhanced frontend using SPDK.
1. Performance metrics, including Prometheus support. 
1. CSI snapshotter support
1. Expose CRD as API or adopt OpenAPI.
1. Longhorn CLI

## Future
1. QoS (depends on SPDK)
1. Backup encryption.
1. Volume encryption.
1. Alert and notification
1. Sharding across different disks.
1. ARM support.
1. Dedicated Longhorn cluster (instead of hyper-converged) support