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

## Longhorn v1.10 (September 2025)

1. V2 Data Engine (Preview)
   - [Volume granular setting parity for V2 to match V1 data engine](https://github.com/longhorn/longhorn/issues/10926)
   - [Volume Expansion](https://github.com/longhorn/longhorn/issues/8022) 
   - [Fast Volume Cloning](https://github.com/longhorn/longhorn/issues/7794)
   - [Interrupt Mode](https://github.com/longhorn/longhorn/issues/9834)
   - Rebuilding
     - [Delta Replica Rebuilding using Delta Snapshot: Control and Data Planes](https://github.com/longhorn/longhorn/issues/10037)
     - [QoS for Volume Replica Rebuilding](https://github.com/longhorn/longhorn/issues/10770)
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
1. [IPv6 for v1 Data Engine on Dual Stack Cluster](https://github.com/longhorn/longhorn/issues/11531) 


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
