| Category | Feature | v1 | v2 | Doc | Note |
| --- | --- | --- | --- | --- | --- |
| Data Protection | Snapshot | ✅ | ✅ | [link](https://longhorn.io/docs/1.9.0/snapshots-and-backups/setup-a-snapshot/) |  |
|  | Backup & Restore | ✅ | ✅ | [link](https://longhorn.io/docs/1.9.0/snapshots-and-backups/backup-and-restore/) |  |
|  | DR Volume | ✅ | ✅ | [link](https://longhorn.io/docs/1.9.0/snapshots-and-backups/setup-disaster-recovery-volumes/) |  |
|  | System Backup & Restore | ✅ | ✅ | [link](https://longhorn.io/docs/1.9.0/advanced-resources/system-backup-restore/) |  |
|  | Snapshot Data Integrity Check | ✅ |  | [link](https://longhorn.io/docs/1.9.0/advanced-resources/data-integrity/snapshot-data-integrity-check/) | Target version: TBU |
| RWX Volume | Creation/Deletion | ✅ | ✅ | [link](https://longhorn.io/docs/1.9.0/nodes-and-volumes/volumes/rwx-volumes/) |  |
|  | Encryption | ✅ | ✅ |  |  |
|  | Migratable RWX Volume | ✅ | ✅ |  |  |
| Volume Operations | Volume Expansion | ✅ |  | [link](https://longhorn.io/docs/1.9.0/nodes-and-volumes/volumes/expansion/), [v2 ticket](https://github.com/longhorn/longhorn/issues/8022) | Target version: v1.10 |
|  | Volume Cloning | ✅ |  | [link](https://longhorn.io/docs/1.9.0/snapshots-and-backups/csi-volume-clone/), [v2 ticket](https://github.com/longhorn/longhorn/issues/7794) | Target version: v1.10 |
|  | Fast Volume Cloning | Not planned |  | [v2 ticket](https://github.com/longhorn/longhorn/issues/7794) | Target version: v1.10 |
|  | Volume Encryption | ✅ | ✅ | [link](https://longhorn.io/docs/1.9.0/advanced-resources/security/volume-encryption/) |  |
|  | Filesystem Trim | ✅ | ✅ | [link](https://longhorn.io/docs/1.9.0/nodes-and-volumes/volumes/trim-filesystem/) |  |
| Replica Scheduling | Replica Scheduling | ✅ | ✅ | [link](https://longhorn.io/docs/1.9.0/nodes-and-volumes/nodes/scheduling/) |  |
|  | Replica Scheduling Strategy |  |  | [link](https://github.com/longhorn/longhorn/issues/5149) | Target version: v1.12 |
| High Availability | Data Locality: disabled and best-effort  | ✅ | ✅ | [link](https://longhorn.io/docs/1.9.0/high-availability/data-locality/) |  |
|  | Data Locality: strict local | ✅ |  |  | Target version: v1.12 |
|  | Auto Balance Replicas | ✅ | ✅ | [link](https://longhorn.io/docs/1.9.0/high-availability/auto-balance-replicas/) |  |
| Recurring Jobs | Recurring Job | ✅ | ✅ | [link](https://longhorn.io/docs/1.9.0/snapshots-and-backups/scheduling-backups-and-snapshots/) |  |
| Replica Rebuilding | Online Full Rebuilding | ✅ | ✅ |  |  |
|  | Online Delta Rebuilding | ✅ |  | [link](https://longhorn.io/docs/1.9.0/advanced-resources/rebuilding/) | Target version: v1.10 |
|  | Online Fast Rebuilding | ✅ |  | [link](https://longhorn.io/docs/1.9.0/advanced-resources/rebuilding/) | Target version: TBU |
|  | Offline Full Rebuilding | ✅ | ✅ | [link](https://longhorn.io/docs/1.9.0/advanced-resources/rebuilding/offline-replica-rebuilding/) |  |
|  | Offline Delta Rebuilding | ✅ |  | [link](https://longhorn.io/docs/1.9.0/advanced-resources/rebuilding/offline-replica-rebuilding/) | Target version: v1.10 |
|  | Offline Fast Rebuilding | ✅ |  | [link](https://longhorn.io/docs/1.9.0/advanced-resources/rebuilding/offline-replica-rebuilding/) | Target version: TBU |
|  | QoS | Not planned |  | [link](https://github.com/longhorn/longhorn/issues/10770) | Target version: v1.10 |
| Backing Image | Creation/Deletion | ✅ | ✅ | [link](https://longhorn.io/docs/1.9.0/advanced-resources/backing-image/backing-image/) |  |
|  | Encryption | ✅ |  | [link](https://longhorn.io/docs/1.9.0/advanced-resources/backing-image/backing-image-encryption/) | **Pending** because Harvester’s CDI won’t use v2 backing image |
|  | Backup | ✅ |  | [link](https://longhorn.io/docs/1.9.0/advanced-resources/backing-image/backing-image-backup/) | **Pending** because Harvester’s CDI won’t use v2 backing image |
| Networking | Storage Network | ✅ | ✅ | [link](https://longhorn.io/docs/1.9.0/advanced-resources/deploy/storage-network/) |  |
|  | IPv4 | ✅ | ✅ |  |  |
|  | IPv6 | ✅ |  | [v1 ticket](https://github.com/longhorn/longhorn/issues/2259), [v2 ticket](https://github.com/longhorn/longhorn/issues/10928) | Target version: v1.12 |
| Orphan Resource | Orphaned replica data management | ✅ | ✅ | [link](https://longhorn.io/docs/1.9.0/advanced-resources/data-cleanup/orphaned-data-cleanup/) |  |
|  | Orphaned instance management | ✅ |  | [link](https://longhorn.io/docs/1.9.0/advanced-resources/data-cleanup/orphaned-instance-cleanup/) | Target version: v1.12 |
| Volume Live Migration | Volume Live Migration | ✅ | ✅ |  |  |
| Engine Live Upgrade | Engine Live Upgrade | ✅ |  | [link](https://longhorn.io/docs/1.9.0/deploy/upgrade/upgrade-engine/) | Target version: v1.10 or v1.11 (TBU) |
| Storage Sharding | Storage Sharding | Not planned |  | [link](https://github.com/longhorn/longhorn/issues/1061) | Target version: TBU |
| Computing Resource | Resource Constraint Strategy |  |  | [link](https://github.com/longhorn/longhorn/issues/6351) | Target version: TBU |
|  | Interruption Mode | Not planned |  | [link](https://github.com/longhorn/longhorn/issues/9834) | Target version: v1.10 |