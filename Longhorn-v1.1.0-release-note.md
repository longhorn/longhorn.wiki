# Highlights
1. Native RWX support (experimental)
1. ARM64 support (experimental)
1. CSI Snapshotter support
    1. CSI Snapshotter is a new beta feature since Kubernetes v1.17. It allows users to create snapshots for volumes directly using the `kubectl` command. In Longhorn's context, those `CSI snapshots` will be mapped into `backups`. So after we add the support, Longhorn users will be able to create/restore backups for the volumes without using the Longhorn UI.
    1. See [here](https://v1-1-0.longhorn.io/docs/1.1.0/snapshots-and-backups/csi-snapshot-support/enable-csi-snapshot-support/) for instructions.
1. Prometheus support
    1. We've added Prometheus endpoints so users can easily use the existing monitoring solution to collect stats about the Longhorn, as well as set up alerts for certain situations.
    1. See [here](https://v1-1-0.longhorn.io/docs/1.1.0/monitoring/) for instructions.

# Enhancements
1. Enhanced failure recovery during Kubernetes node failure
    1. Implement automatic recovery for the StatefulSets.
1. Better operation support
    1. Automatically remove node when the node removed from Kubernetes.
    1. Support moving the disk to another node automatically, e.g. for AWS ASG.
    1. Rebuild based on existing replica after the node temporarily disconnected.
    1. Pause replica rebuild for server maintenance
    1. Replica eviction for the nodes/disks.
1. Support `Data Locality` option to always keep a replica local to the engine.
    1. The data locality feature will always try to keep a replica local to the workload, which guarantees even when the network interruption happens, the volume will continue working for the local workload. Check [here](https://v1-1-0.longhorn.io/docs/1.1.0/high-availability/data-locality/) for more details.
1. Improvement performance via removing revision counter (experimental)
1. Allow volume creation with degraded availability.

# Release note
1. The minimal required Kubernetes version for Longhorn v1.1.0 is **v1.16**. See [here](https://github.com/longhorn/longhorn/issues/1883) for details.
2. The minimal required Kubernetes version for Longhorn with CSI Snapshotter is **v1.17**. Please follow the instruction [here](https://v1-1-0.longhorn.io/docs/1.1.0/snapshots-and-backups/csi-snapshot-support/enable-csi-snapshot-support/) to install the CSI Snapshot Controller in your Kubernetes cluster if you want to use the CSI snapshot feature. 

# Upgrade
Live upgrade from v1.0.x is supported.