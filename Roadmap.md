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

## Longhorn v1.14 (Jan 2027)

- V2 Data Engine
   - [Support SCSI-3/NVMe Persistent Reservation - Experimental](https://github.com/longhorn/longhorn/issues/12055)
- Local Data Engine
   - [`strict-local` Data Engine - Preview](https://github.com/longhorn/longhorn/issues/13481)
- [In-Place IM Pod CPU Resource Resize Support](https://github.com/longhorn/longhorn/issues/11029) 
- [Volume Group Backup](https://github.com/longhorn/longhorn/issues/2128)
- [Encrypt Backup Without In-Cluster Volume Encryption](https://github.com/longhorn/longhorn/issues/5220) 
- [Securely Erase Data when Deleting Volumes, Trim FS volume](https://github.com/longhorn/longhorn/issues/7699)
- [Support Configuring IP Stack in Dual-Stack Setup](https://github.com/longhorn/longhorn/issues/13050)
- [MCP Server](https://github.com/longhorn/longhorn/issues/14040)

# Planned Releases

## Longhorn v1.15 (May 2027)
- V2 Data Engine
   - [Support IO Control and Throttle for V2 Volumes](https://github.com/longhorn/longhorn/issues/9265)
   - [RDMA Transport Support (Experimental)](https://github.com/longhorn/longhorn/issues/13796)
- `strict-local` Data Engine - GA
- [Sharding Storage - Preview](https://github.com/longhorn/longhorn/issues/12822)
- [Instance Manager Resource Request Strategy](https://github.com/longhorn/longhorn/issues/6351)
- [Storage Topology-Aware Scheduling of Replicas](https://github.com/longhorn/longhorn/issues/1790)
- [Support ReadOnlyMany Access Mode](https://github.com/longhorn/longhorn/issues/5041)

## Longhorn v1.16 (Sep 2027)
- Sharding Storage - GA
- Object Storage - Experimental
- [RWX Volume Performance Enhancement](https://github.com/longhorn/longhorn/issues/13330)
- [Support Resource Constraints for Longhorn Components](https://github.com/longhorn/longhorn/issues/8332)
- [Replica scheduling Enhancement](https://github.com/longhorn/longhorn/issues/5149)
- [GitOps-Aware Volume Config Update](https://github.com/longhorn/longhorn/issues/5995)✅