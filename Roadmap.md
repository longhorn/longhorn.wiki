> [!Important]
> The Roadmap presented herein outlines our tentative plans, which are subject to modification based on various factors over time. This document should not be construed as a binding commitment to delivery. Rather, its primary purpose is to provide insight into our intended objectives and strategic direction.
> 
> For precise release schedules, please refer to the milestones page at https://github.com/longhorn/longhorn/milestones.
>
> Regarding the release cadence, please refer to [Release Schedule](https://github.com/longhorn/longhorn/wiki/Release-Schedule-&-Support). 
> In general, there are three minor releases per year, occurring in January, May, and September.

# Upcoming Releases

## Longhorn v1.10 (September 2025)

1. V2 Data Engine (Preview)
   - [Volume granular setting parity for V2 to match V1 data engine](https://github.com/longhorn/longhorn/issues/10926)
   - [Volume Expansion](https://github.com/longhorn/longhorn/issues/8022) 
   - [Fast Volume Cloning](https://github.com/longhorn/longhorn/issues/7794)
   - [Interrupt Mode](https://github.com/longhorn/longhorn/issues/9834)
   - Rebuilding
     - [Delta Replica Rebuilding using Delta Snapshot: Control and Data Planes](https://github.com/longhorn/longhorn/issues/10037)
     - [QoS for Volume Replica Rebuilding](https://github.com/longhorn/longhorn/issues/10770)
   - Scheduling
     - [Target and Initiator are on cross nodes](https://github.com/longhorn/longhorn/issues/7124)
1. Backup and Restore
   - [Configurable Backup Block Size](https://github.com/longhorn/longhorn/issues/5215)
1. [IPv6 for v1 Data Engine](https://github.com/longhorn/longhorn/issues/2259) 

# Planned Releases

## Longhorn v1.11 (January 2026)

1. V2 Data Engine (Preview)
   - [Single Logical Volume Store Across Multiple Disks](https://github.com/longhorn/longhorn/issues/10260)
   - [Volume Live Upgrade](https://github.com/longhorn/longhorn/issues/9104)
1. [Encrypt Backup Without In-Cluster Volume Encryption](https://github.com/longhorn/longhorn/issues/5220) 
1. [Resource Constraint Strategy](https://github.com/longhorn/longhorn/issues/6351)
1. Replica Rebuilding Improvement for IO-intensive volumes

## Longhorn v1.12 (May 2026)

1. V2 Data Engine
   - [IPv6 for V2 Data Engine](https://github.com/longhorn/longhorn/issues/10928)
   - Strict-Local Volume 
   - Sharding (Experimental)
   - [In-Cluster Cold Volume Migration from v1 to v2 Data Engine](https://github.com/longhorn/longhorn/issues/7267)
1. RWX Volume
   - [RWX Share Manager HA](https://github.com/longhorn/longhorn/issues/9117) (GA)
1. Access Mode Supportability
   - [ReadOnlyMany](https://github.com/longhorn/longhorn/issues/5041)
   - [ReadWriteOncePod](https://github.com/longhorn/longhorn/issues/9727)
1. [Volume Group](https://github.com/longhorn/longhorn/issues/2128)
   - Application consistent backup and restore
   - Soft/Hard anti-affinity option for the volume group
1. [Replica Scheduling Strategy](https://github.com/longhorn/longhorn/issues/5149)


## Longhorn v1.13 (Sep 2026)
1. V2 Data Engine
1. [Restore Volume from Orphaned Replica Directory](https://github.com/longhorn/longhorn/issues/469).

# Previous releases

## Longhorn v1.9 (May 2025)

1. V2 Data Engine (Experimental)
   - Performance
     - [UBLK frontend support](https://github.com/longhorn/longhorn/issues/9456)✅
   - Rebuilding
     - [Delta Replica Rebuilding using Delta Snapshot: SPDK](https://github.com/longhorn/longhorn/issues/10039) ✅
   - [Storage network](https://github.com/longhorn/longhorn/issues/9672) ✅
   - [V2 volume offline replica rebuilding](https://github.com/longhorn/longhorn/issues/8443)✅
1. Backup and Restore
   - [Recurring System Backup](https://github.com/longhorn/longhorn/issues/6534) ✅
1. [Deprecate v1beta1 API](https://github.com/longhorn/longhorn/issues/10250) ✅

## Longhorn v1.8 (January 2025)

1. V2 Data Engine (Experimental)
   - OS Supportability
     - [Talos Support](https://github.com/longhorn/longhorn/issues/7791) ✅
   - Performance 
     - [Configurable CPU Cores](https://github.com/longhorn/longhorn/issues/8835) ✅
   - Scheduling
     - [Data Locality](https://github.com/longhorn/longhorn/issues/9371) ✅
   - Data Recovery
     - Replica Rebuilding
       - [Delta Replica Rebuilding using Snapshot Checksum: SPDK](https://github.com/longhorn/longhorn/issues/5573) ✅
       - [Delta Replica Rebuilding using Snapshot Checksum: Data and Control Planes](https://github.com/longhorn/longhorn/issues/9488) ✅
     - [Auto Salvage](https://github.com/longhorn/longhorn/issues/8430) ✅
     - [Disaster Recovery Volume](https://github.com/longhorn/longhorn/issues/6613) ✅
   - Backing Image
     - [Backing Image Volume: Download and Upload](https://github.com/longhorn/longhorn/issues/6341) ✅
   - Volume Operations
     - [Volume Live Migration](https://github.com/longhorn/longhorn/issues/6361) ✅
     - [Volume Encryption](https://github.com/longhorn/longhorn/issues/7355) ✅

1. [Multiple Backup Stores](https://github.com/longhorn/longhorn/issues/5411) ✅
1. [Support Longhorn Installation by Helm Controller](https://github.com/longhorn/longhorn/issues/9506) ✅

## Longhorn v1.7 (August 2024)

1. [Longhorn Engine v2](https://github.com/longhorn/longhorn/issues/6229) (Experimental)
    - [Online Replica Rebuilding](https://github.com/longhorn/longhorn/issues/7199)✅
    - [Volume Live Upgrade - Data Plane](https://github.com/longhorn/longhorn/issues/6001)✅
    - [Volume Trim](https://github.com/longhorn/longhorn/issues/7534)✅
    - [Block-type Disk Supports SPDK AIO, NVMe and VirtIO Bdev Drivers](https://github.com/longhorn/longhorn/issues/7672)✅
1. [Container-Optimized OS Support](https://github.com/longhorn/longhorn/issues/6165)✅
1. [RWX Share Manager HA](https://github.com/longhorn/longhorn/issues/6205) (Experimental)✅
1. [Backing Image-based Volume Encryption](https://github.com/longhorn/longhorn/issues/7051)✅
1. [Disk-based Replica Auto Rebalancing](https://github.com/longhorn/longhorn/issues/4105)✅
1. [Longhorn CLI](https://github.com/longhorn/longhorn/issues/7927)✅
1. [v1 Data Engine General Performance Improvement](https://github.com/longhorn/longhorn/issues/8436)✅
1. [Support Periodic and On-Demand Full Backups to Enhance Backup Reliability](https://github.com/longhorn/longhorn/issues/7070)✅
1. [Volume Cloning Enhancement](https://github.com/longhorn/longhorn/issues/2907)✅
1. [Use `fsfreeze` Instead of `sync` Before Snapshot](https://github.com/longhorn/longhorn/issues/2187)✅

## Longhorn v1.6 (February 2024)

1. Longhorn Data Engine v2 - Experimental
   - [Snapshot & Revert](https://github.com/longhorn/longhorn/issues/6137)
   - [Backup & Restore](https://github.com/longhorn/longhorn/issues/6138)
   - [Non-disruptive volume during IM pod restart](https://github.com/longhorn/longhorn/issues/7357)
   - [ARM64 Support](https://github.com/longhorn/longhorn/issues/6021)
1. [Block Volume Encryption](https://github.com/longhorn/longhorn/issues/4883)
1. [Talos Support](https://github.com/longhorn/longhorn/issues/3161)
1. [OKD Support](https://github.com/longhorn/longhorn/issues/1831)
1. [Backing Image Backup & Restore](https://github.com/longhorn/longhorn/issues/5821)
1. [Node Drain Policy Improvement](https://github.com/longhorn/longhorn/issues/2238)
1. [Snapshot Space Management](https://github.com/longhorn/longhorn/issues/6563)
1. [Non-Disruptive Volume-related Setting Update](https://github.com/longhorn/longhorn/issues/7173)

## Longhorn v1.5 (July 2023)

1. [Longhorn Engine v2 base on SPDK - Experimental](https://github.com/longhorn/longhorn/issues/5751)
1. [Cluster Autoscaler - GA](https://github.com/longhorn/longhorn/issues/5238)
1. [Instance Manager Engine/Replica Consolidation](https://github.com/longhorn/longhorn/issues/5208)
1. [Auto Trim via Recurring Job](https://github.com/longhorn/longhorn/issues/5186)
1. [RWX Volume Trim](https://github.com/longhorn/longhorn/issues/5143)
1. [Azure Blob Storage Backup Store](https://github.com/longhorn/longhorn/issues/1309)
1. [CIFS Backup Store](https://github.com/longhorn/longhorn/issues/3599)
1. [Backup Compression Methods](https://github.com/longhorn/longhorn/issues/5189)
1. [Upgrade Path Enforcement](https://github.com/longhorn/longhorn/issues/5131)
1. [Backing Image Management via CSI VolumeSnapshot](https://github.com/longhorn/longhorn/issues/5005)
1. [Kubernetes Upgrade Node Drain Policy](https://github.com/longhorn/longhorn/issues/5549)
1. [Snapshot Delete/Cleanup Recurring Jobs](https://github.com/longhorn/longhorn/issues/3836)

## Longhorn v1.4 (December 2022)

1. Reclaim/Trim volume space
1. Longhorn system backup & restore
    - Support rollback due to e.g. upgrade failure
    - Support reinstalling Longhorn system without deleting data on disk.
1. Replica snapshot rebuilding speedup
   - Rebuild with ahead-of checksum
   - Improve rebuild sensitivity due to intermittent timeout
1. Online volume expansion
1. K8s 1.25 support (PSP replacement) 
1. Data integrity improvement
   - Data integrity improvement based on volume head + snapshots
   - Snapshot ahead-of checksum
   - Bit Rot protection to avoid data degradation based on snapshot-based checksum 
1. Support bundle enhancement
1. Local volume via Data Locality strict mode
1. RWX support - GA
1. ARM64 support - GA

## Longhorn v1.3 (June 2022)

1. CSI Snapshot support for Longhorn snapshot
1. Kubernetes native API support w/ Admission and Conversion Webhooks
1. Storage network
1. Backing image download
1. Secured communication (mTLS) among control/data plane components
1. Upgrade path enhancement
1. Resource-efficient snapshot purge
1. Public Cloud managed Kubernetes Cluster support
1. s390x support (experimental)

## Longhorn v1.2 (September 2021)

1. Encryption.
    1. At rest, in transit, and backup.
1. Backing image support
    1. Including uploading and creating a backing image from a volume.
1. Volume clone

## Longhorn v1.1

1. More improvements to Kubernetes node failure handling.
    1. Implement automatic recovery for the StatefulSets.
1. Automatically remove the node when the node is removed from Kubernetes.
1. Support moving the disk to another node automatically, e.g. for AWS ASG.
1. Rebuild based on the existing replica after the node is temporarily disconnected.
1. Pause replica rebuild for server maintenance
1. Replica eviction for the nodes/disks.
1. Native RWX support, via NFS
1. Performance metrics, including Prometheus support.
1. Alert and notification
1. CSI snapshooter support
1. Support the `Data Locality` option always to keep a replica local to the engine
1. Improvement performance via removing the revision counter
1. ARM support (experimental).
✅