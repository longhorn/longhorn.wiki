Please check the latest updates from https://longhorn.io/docs/1.12.0/v1-v2-volume-behavior-and-feature-parity/ or https://longhorn.io/docs/latest/v1-v2-volume-behavior-and-feature-parity/.

## Features for V1 and V2

| Category | Feature | v1 | v2 | Doc | Target version |
| --- | --- | --- | --- | --- | --- |
| Data Protection | Snapshot | ✅ | ✅ | [link](https://longhorn.io/docs/1.9.0/snapshots-and-backups/setup-a-snapshot/) |  |
|  | Backup & Restore | ✅ | ✅ | [link](https://longhorn.io/docs/1.9.0/snapshots-and-backups/backup-and-restore/) |  |
|  | DR Volume | ✅ | ✅ | [link](https://longhorn.io/docs/1.9.0/snapshots-and-backups/setup-disaster-recovery-volumes/) |  |
|  | System Backup & Restore | ✅ | ✅ | [link](https://longhorn.io/docs/1.9.0/advanced-resources/system-backup-restore/) |  |
|  | Snapshot Data Integrity Check | ✅ |  | [link](https://longhorn.io/docs/1.9.0/advanced-resources/data-integrity/snapshot-data-integrity-check/) | TBU |
| RWX Volume | Creation/Deletion | ✅ | ✅ | [link](https://longhorn.io/docs/1.9.0/nodes-and-volumes/volumes/rwx-volumes/) |  |
|  | Encryption | ✅ | ✅ |  |  |
|  | Migratable RWX Volume | ✅ | ✅ |  |  |
| Volume Operations | Volume Expansion | ✅ | ✅ | [link](https://longhorn.io/docs/1.9.0/nodes-and-volumes/volumes/expansion/), [v2 ticket](https://github.com/longhorn/longhorn/issues/8022) |  |
|  | Volume Cloning | ✅ | ✅ | [link](https://longhorn.io/docs/1.9.0/snapshots-and-backups/csi-volume-clone/), [v2 ticket](https://github.com/longhorn/longhorn/issues/7794) |  |
|  | Fast Volume Cloning | ❌ | ✅ | [v2 ticket](https://github.com/longhorn/longhorn/issues/7794) |  |
|  | Volume Encryption | ✅ | ✅ | [link](https://longhorn.io/docs/1.9.0/advanced-resources/security/volume-encryption/) |  |
|  | Filesystem Trim | ✅ | ✅ | [link](https://longhorn.io/docs/1.9.0/nodes-and-volumes/volumes/trim-filesystem/) |  |
| Replica Scheduling | Replica Scheduling | ✅ | ✅ | [link](https://longhorn.io/docs/1.9.0/nodes-and-volumes/nodes/scheduling/) |  |
|  | Replica Scheduling Strategy |  |  | [link](https://github.com/longhorn/longhorn/issues/5149) | v1.13 |
| High Availability | Data Locality: disabled and best-effort  | ✅ | ✅ | [link](https://longhorn.io/docs/1.9.0/high-availability/data-locality/) |  |
|  | Data Locality: strict local | ✅ |  |  | TBD |
|  | Auto Balance Replicas | ✅ | ✅ | [link](https://longhorn.io/docs/1.9.0/high-availability/auto-balance-replicas/) |  |
| Recurring Jobs | Recurring Job | ✅ | ✅ | [link](https://longhorn.io/docs/1.9.0/snapshots-and-backups/scheduling-backups-and-snapshots/) |  |
| Replica Rebuilding | Online Full Rebuilding | ✅ | ✅ |  |  |
|  | Online Delta Rebuilding | ✅ | ✅ | [link](https://longhorn.io/docs/1.9.0/advanced-resources/rebuilding/) |  |
|  | Online Fast Rebuilding | ✅ |  | [link](https://longhorn.io/docs/1.9.0/advanced-resources/rebuilding/) | TBU |
|  | Offline Full Rebuilding | ✅ | ✅ | [link](https://longhorn.io/docs/1.9.0/advanced-resources/rebuilding/offline-replica-rebuilding/) |  |
|  | Offline Delta Rebuilding | ✅ | ✅ | [link](https://longhorn.io/docs/1.9.0/advanced-resources/rebuilding/offline-replica-rebuilding/) |  |
|  | Offline Fast Rebuilding | ✅ |  | [link](https://longhorn.io/docs/1.9.0/advanced-resources/rebuilding/offline-replica-rebuilding/) | TBU |
|  | QoS | ❌ | ✅ | [link](https://github.com/longhorn/longhorn/issues/10770) | |
| Backing Image | Creation/Deletion | ✅ | ❌ (deprecated, replaced by CDI) | [link](https://longhorn.io/docs/1.9.0/advanced-resources/backing-image/backing-image/) |  |
|  | Encryption | ✅ | ❌ (deprecated, replaced by CDI) | [link](https://longhorn.io/docs/1.9.0/advanced-resources/backing-image/backing-image-encryption/) | |
|  | Backup | ✅ | ❌ (deprecated, replaced by CDI) | [link](https://longhorn.io/docs/1.9.0/advanced-resources/backing-image/backing-image-backup/) | |
| Networking | Storage Network | ✅ | ✅ | [link](https://longhorn.io/docs/1.9.0/advanced-resources/deploy/storage-network/) |  |
|  | IPv4 | ✅ | ✅ |  |  |
|  | IPv6 | ✅ | ✅ | [v1 ticket](https://github.com/longhorn/longhorn/issues/2259), [v2 ticket](https://github.com/longhorn/longhorn/issues/10928) | v1.12 |
| Orphan Resource | Orphaned replica data management | ✅ | ✅ | [link](https://longhorn.io/docs/1.9.0/advanced-resources/data-cleanup/orphaned-data-cleanup/) |  |
|  | Orphaned instance management | ✅ |  | [link](https://longhorn.io/docs/1.9.0/advanced-resources/data-cleanup/orphaned-instance-cleanup/) | v1.12 |
| Volume Live Migration | Volume Live Migration | ✅ | ✅ |  |  |
| Engine Live Upgrade | Engine Live Upgrade | ✅ |  | [link](https://longhorn.io/docs/1.9.0/deploy/upgrade/upgrade-engine/) | v1.11 |
| Storage Sharding | Storage Sharding | Not planned |  | [link](https://github.com/longhorn/longhorn/issues/1061) | TBU |
| Computing Resource | Resource Constraint Strategy |  |  | [link](https://github.com/longhorn/longhorn/issues/6351) | TBU |
|  | Interruption Mode | Not planned | ✅ (partially) | [link](https://github.com/longhorn/longhorn/issues/9834) and [link](https://github.com/longhorn/longhorn/issues/11662) | v1.12 |

## V2 Only Features

TBU