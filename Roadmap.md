Updated at: 04/22/2020

## HA
1. Improve Kubernetes node failure (context: https://longhorn.io/docs/0.8.0/users-guide/node-failure/)

## Performance
1. Improvement via removing revision counter
1. Performance enhanced frontend using SPDK.
1. QoS (depends on SPDK)
1. Data locality

## Maintenance
1. Rebuild based on existing replica after the node temporarily disconnected.
1. Pause replica rebuild for server maintenance
1. Replica eviction for the nodes to be removed.

## Kubernetes
1. CSI snapshotter support

## Usability
1. Alert and notification
1. Longhorn CLI
1. Performance metrics, including Prometheus support. 
1. Migration tool from other storage vendors to Longhorn

## Backup and restore
1. Application backup and restore

## API
1. Expose CRD as API or adapt OpenAPI.

## Availability
1. Sharding across different disks.
1. ARM support.
1. Dedicated Longhorn cluster (instead of hyper-converged) support