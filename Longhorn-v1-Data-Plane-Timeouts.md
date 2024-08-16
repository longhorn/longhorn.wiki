# Purpose

There are a number of configurable (and unconfigurable) timeouts in the Longhorn v1 data plane. This wiki page attempts track their various uses.

# Overview

Diagram in progress.

# Timeouts

## scsiTimeout / SCSI command timer

Not configurable. Defaults to sixty seconds.

https://github.com/longhorn/longhorn-engine/blob/315faca6b247c2a25b756c331056e5c7a9b981ba/pkg/controller/init_frontend.go#L16

Written to `/sys/block/sd*/device/timeout`.

https://github.com/longhorn/longhorn-engine/blob/315faca6b247c2a25b756c331056e5c7a9b981ba/vendor/github.com/longhorn/go-iscsi-helper/iscsi/initiator.go#L78

This is the `SCSI command timer`. If a PARTICULAR SCSI command doesn't return before the timer expires, the host attempts error recovery.

https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/7/html/storage_administration_guide/scsi-command-timer-device-status

It is probably possible for us to hit this timeout when the disk or network is slow. Even if SOME I/Os are completing (and thus the lower layer timeouts aren't being breached), a PARTICULAR I/O might take too long.

WIP notes: This is DIFFERENT from the timeout hit in https://github.com/longhorn/longhorn/issues/8382. That one seems to be in the iSCSI error recovery handling.

## iSCSIAbortTimeout (TODO)

## iscsiTargetRequestTimeout / request_timeout

Indirectly configurable. Currently seven seconds longer than `engineReplicaTimeout`.

https://github.com/longhorn/longhorn-engine/blob/315faca6b247c2a25b756c331056e5c7a9b981ba/pkg/controller/init_frontend.go#L48-L55

Passed to `tgtd` as a `bsopt` (backing store option). Understood by `liblonghorn` as an option for the Longhorn `tgtd` backing store.

* https://github.com/longhorn/longhorn-engine/blob/315faca6b247c2a25b756c331056e5c7a9b981ba/vendor/github.com/longhorn/go-iscsi-helper/longhorndev/dev.go#L98
* https://github.com/longhorn/longhorn-engine/blob/315faca6b247c2a25b756c331056e5c7a9b981ba/vendor/github.com/longhorn/go-iscsi-helper/iscsi/target.go#L76-L94

Employs a mechanism very similar to `engineReplicaTimeout`, except for messages between `tgtd` and `longhorn-engine`. If `tgtd` receives no response from `longhorn-engine` in `iscsiTargetRequestTimeout / request_timeout`, `liblonghorn` and `tgtd` return `EFAULT` and a medium error to the iSCSI initiator.

* https://github.com/rancher/liblonghorn/blob/53d1c063b95efc8d949b095bd4bf04637230265f/src/longhorn_rpc_client.c#L38-L76
* https://github.com/rancher/liblonghorn/blob/53d1c063b95efc8d949b095bd4bf04637230265f/src/longhorn_rpc_client.c#L380-L382
* https://github.com/rancher/tgt/blob/64a3443ad6ab829343167e744a757d8ec044185a/usr/bs_longhorn.c#L104-L108

We probably shouldn't hit this timeout ever, as long as it remains longer than `engineReplicaTimeout`. This is because connection issues between `tgtd` and `longhorn-engine` (which run on the same node) are unlikely. In the event of real network or disk I/O delays, `longhorn-engine` will probably crash due to `engineReplicaTimeout` in its replica connections, directly closing the `tgtd` to `longhorn-engine` connection, and immediately causing errors.

## engineReplicaTimeout

Directly configurable with the `engine-replica-timeout` setting. Defaults to eight seconds.

Employs a mechanism very similar to `iscsiTargetRequestTimeout / request_timeout`, except for messages between an engine and its replicas. If the engine receives no response from a replica within `engineReplicaTimeout`, it marks that replica as ERR. If eventually all replicas are marked as ERR in this way, the engine crashes.