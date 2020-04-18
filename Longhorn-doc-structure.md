The Longhorn Documentation

* What is Longhorn?
* Architecture
* Concepts (rename from `Longhorn Concepts`)
* Terminology
* Contributing

Deploy Longhorn

* Installation (previously Installation Requirements)
  * Install as a Rancher Catalog App
  * Install With Kubectl
  * Install with Helm
* Accessing the UI
    * Create NGINX Ingress Controller with Basic Authentication
* Uninstall Longhorn (catherine note: The Hugo theme doesn't allow childless docs to come before docs with children, so I've placed it at the end of the section)
* Best Practise Configuration (previously Configuration Reference)
* Upgrade
  * Upgrading Longhorn Manager
    * From v0.7.0+
    * From v0.6.2 to v0.7.0
    * (remove From v0.3.0)
    * (remove From v0.2.0 and Older)
  * Upgrading Longhorn Engine

Volumes and Nodes

* Create Longhorn Volumes
* Workload Identification for a Volume
* Storage Tags
* Volume Expansion
* Multiple Disk Support

Snapshots and Backups

* Snapshot (including create, delete, revert snapshot)
* Backup and Restore
    * Setting a Backup Target (merge with Set up BackupStores as BackupTargets)
    * Create a Backup
    * Restore from a backup
* Recurring Snapshots and Backups
* Disaster Recovery Volumes (renamed)

High Availability

* Recover volume after unexpected detachment
* Node Failure Handling with Longhorn
* Recover from a Longhorn replica without system installed(new)
* Recover from a Longhorn backup without system installed (renamed from restore-from-file)

User guide
* Dynamic provisioning volume using Storage Class
* Create volume and create PV/PVC manually
* Restoring Volumes for Kubernetes StatefulSets
* Maintenance (new)
* Examples

Advanced Resources

* Settings reference (add explanations to every setting)
* Deploy
    * Customizing Default Settings
    * Air Gap Installation
    * Taints and Tolerations
* OS/Distro specific configuration
    * Longhorn CSI on K3s (renamed)
    * Longhorn CSI on RKE and CoreOS (renamed)
    * (I remember to have a GKE one somewhere should be here too.)
* Use Longhorn volume as an iSCSI Target (renamed)
* Migrating from the Flexvolume Driver to CSI
* Troubleshooting