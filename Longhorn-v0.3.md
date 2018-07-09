# Schedule

* Target date: July 2018

# Milestones

* [v0.3 Milestone](https://github.com/rancher/longhorn/milestone/1)

# Release Goals

## Overview
Longhorn v0.3 will be a major feature release. It will be an alpha quality release. Don't use it in production.

Starting from v0.3, we will support upgrade from the previous Longhorn release.

Starting from v0.3, we will also start to make minor releases for the stable fixes.

## Features in plan
Below are the features we're planning for the release, subject to change:
* **Upgrade support**
  * [**Engine upgrade**](../issues/44) - Engine can be upgraded from v0.3 to v0.3+ without volume downtime. Upgrading from v0.2 to v0.3 would incur volume downtime.
  * [**Manager upgrade**](../issues/86) - Manager can be upgraded from previous release, with API downtime. No downtime for the Longhorn volumes (except from v0.2 to v0.3).
* [**Container Storage Interface(CSI)**](../issues/50) - Support CSI as the Kubernetes storage driver for Kubernetes v1.10+. It will eventually replaced our Flexvolume driver in the future.
* [**S3 backup target**](../issues/52) - Support S3 as the backup target.
* [**iSCSI endpoint**](../issues/59) - Support iSCSI as an alternative volume frontend.
* [**Base image**](../issues/78) - Support using [RancherVM base image](https://github.com/rancher/vm/blob/master/docs/images.md#build-vm-container-images) to be used as the base for the volume, so the user will able to start a VM using Longhorn volume as root image.
* [**Rancher OS**](../issues/10) - Support using RancherOS as the node OS.
* [**RancherVM live migration**](../issues/87) - Support RancherVM live migration with Longhorn volume as the root image.
* [**Multiple disk with capacity based scheduling**](../issues/47) - User can update the node config and set desired disk (mounted to a node directory) to store Longhorn volume data. Longhorn can choose where to place the volume data depends on how much space the disk had left.
* **Progress Report** - [Rebuild](../issues/46), [Backup](../issues/45), [Restore](../issues/48) will report progress in percentage to the UI.
* [**Websocket support**](../issues/93) - UI will get the up to date information without refreshing.