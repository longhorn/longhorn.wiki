# Highlights
1. Native RWX support (experimental)
1. ARM64 support (experimental)
1. CSI Snapshotter support
1. Prometheus support
1. Enhanced failure recovery during Kubernetes node failure
    1. Implement automatic recovery for the StatefulSets.
1. Better operation support
    1. Automatically remove node when the node removed from Kubernetes.
    1. Support moving the disk to another node automatically, e.g. for AWS ASG.
    1. Rebuild based on existing replica after the node temporarily disconnected.
    1. Pause replica rebuild for server maintenance
    1. Replica eviction for the nodes/disks.
1. Support `Data Locality` option to always keep a replica local to the engine
1. Improvement performance via removing revision counter (experimental)

# Release note

# Upgrade