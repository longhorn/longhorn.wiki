> [!Important]
> The Roadmap presented herein outlines our tentative plans, which are subject to modification based on various factors over time. This document should not be construed as a binding commitment to delivery. Rather, its primary purpose is to provide insight into our intended objectives and strategic direction.
> 
> For precise release schedules, please refer to the milestones page at https://github.com/longhorn/longhorn/milestones.
>
> Regarding the release cadence, please refer to [Release Schedule](https://github.com/longhorn/longhorn/wiki/Release-Schedule-&-Support). 
> In general, there are three minor releases per year, occurring in January, May, and September.
>
> This page primarily outlines the highlighted features in the [upcoming release roadmap](#upcoming-releases). For previous releases, please refer to [[Release History]].

# Upcoming Releases

## Longhorn v1.11 (January 2026)

1. V2 Data Engine (Preview)
1. Rebuilding
   - [[FEATURE] Scale replica rebuilding speed form multiple healthy replicas](https://github.com/longhorn/longhorn/issues/11331) ✅
1. Scheduling
   - [[FEATURE] Support StorageClass allowedTopologies for Longhorn volumes](https://github.com/longhorn/longhorn/issues/12261) ✅
   - [Replica Auto Balance Across Nodes based on Node Disk Space Consumption](https://github.com/longhorn/longhorn/issues/10512) ✅
1. Networking
   - [IPv6 for v1 Data Engine on Dual Stack Cluster](https://github.com/longhorn/longhorn/issues/11531) ✅
   - [Support extra network interface (not only storage network) on the share manager pod](https://github.com/longhorn/longhorn/issues/10269) ✅
1. Monitoring and Diagnosis
   - [Monitor Node Disk Health](https://github.com/longhorn/longhorn/issues/12016) ✅
1. AccessMode Supportability
   - [[FEATURE] Add support for ReadWriteOncePod access mode](https://github.com/longhorn/longhorn/issues/9727) ✅

# Planned Releases

## Longhorn v1.12 (May 2026)

1. V2 Data Engine
   - [IPv6 for V2 Data Engine](https://github.com/longhorn/longhorn/issues/10928)
   - [Sharding (Experimental)](https://github.com/longhorn/longhorn/issues/1061)
   - [V2 volume supports cross-node initiator and target](https://github.com/longhorn/longhorn/issues/7124)
   - [Volume Live Upgrade](https://github.com/longhorn/longhorn/issues/9104)
   - [Cleanup orphaned volume runtime resources if the v2 resources already deleted](https://github.com/longhorn/longhorn/issues/10933)

## Longhorn v1.13 (Sep 2026)
1. V2 Data Engine
   - Strict-Local Volume 
   - [In-Cluster Cold Volume Migration from v1 to v2 Data Engine](https://github.com/longhorn/longhorn/issues/7267)
1. [Restore Volume from Orphaned Replica Directory](https://github.com/longhorn/longhorn/issues/469).
1. [Volume Group](https://github.com/longhorn/longhorn/issues/2128)
   - Application consistent backup and restore
   - Soft/Hard anti-affinity option for the volume group
1. RWX Volume
   - [RWX Share Manager HA](https://github.com/longhorn/longhorn/issues/9117) (GA)
1. AccessMode Supportability
   - [ReadOnlyMany](https://github.com/longhorn/longhorn/issues/5041)
1. [Encrypt Backup Without In-Cluster Volume Encryption](https://github.com/longhorn/longhorn/issues/5220) 
1. [Replica Scheduling Strategy](https://github.com/longhorn/longhorn/issues/5149)
