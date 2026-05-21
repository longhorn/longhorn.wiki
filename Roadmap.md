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

## Longhorn v1.12 (May 2026)

> [!NOTE]
> V2 Data Engine Fast Cloning and Sharding (Experimental) are rescheduled and planned for v1.12.1 in July.

1. V2 Data Engine
   - [Decouple V2 Data Engine Initiator and Target Placement](https://github.com/longhorn/longhorn/issues/7124)
   - [V2 Data Engine Fast Cloning](https://github.com/longhorn/longhorn/issues/12552)
   - [IPv6 for V2 Data Engine](https://github.com/longhorn/longhorn/issues/10928)
   - [Support IPv4/IPv6 Dual-Stack with IPv6 Family First or IPv4 Family First](https://github.com/longhorn/longhorn/issues/11531)
   - [Sharding (Experimental)](https://github.com/longhorn/longhorn/issues/1061) 
1. [Support On-demand Snapshot Checksum Calculation](https://github.com/longhorn/longhorn/issues/11442)


# Planned Releases

## Longhorn v1.13 (Sep 2026)
1. V2 Data Engine
   - [Volume Live Upgrade](https://github.com/longhorn/longhorn/issues/9104)
   - Strict-Local Volume 
   - [In-Cluster Cold Volume Migration from v1 to v2 Data Engine](https://github.com/longhorn/longhorn/issues/7267)
   - [Cleanup orphaned volume runtime resources if the v2 resources already deleted](https://github.com/longhorn/longhorn/issues/10933)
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
1. [Instance Manager Resource Request Strategy](https://github.com/longhorn/longhorn/issues/6351)
