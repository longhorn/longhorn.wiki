# Purpose

There are a number of configurable (and unconfigurable) timeouts in the Longhorn v1 data plane. This wiki page attempts track their various uses.

# Overview

![Timeouts](https://github.com/user-attachments/assets/9b29b86e-0afb-480a-8797-b9ae7fe61d3b)

# Longhorn-managed timeouts

## scsiTimeout / SCSI command timer

Not configurable. Defaults to sixty seconds.

https://github.com/longhorn/longhorn-engine/blob/315faca6b247c2a25b756c331056e5c7a9b981ba/pkg/controller/init_frontend.go#L16

Written to `/sys/block/sd*/device/timeout`.

https://github.com/longhorn/longhorn-engine/blob/315faca6b247c2a25b756c331056e5c7a9b981ba/vendor/github.com/longhorn/go-iscsi-helper/iscsi/initiator.go#L78

This is the `SCSI command timer`. If a PARTICULAR SCSI command doesn't return before the timer expires, the host attempts error recovery.

https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/7/html/storage_administration_guide/scsi-command-timer-device-status

It is probably possible for us to hit this timeout when the disk or network is slow. Even if SOME I/Os are completing (and thus the lower layer timeouts aren't being breached), a PARTICULAR I/O might take too long.

## iscsiAbortTimeout / abort_timeout

Not configurable. Defaults to fifteen seconds.

* https://github.com/longhorn/longhorn-engine/blob/315faca6b247c2a25b756c331056e5c7a9b981ba/pkg/controller/init_frontend.go#L17
* https://github.com/longhorn/longhorn-engine/blob/315faca6b247c2a25b756c331056e5c7a9b981ba/pkg/controller/init_frontend.go#L30-L31

Passed to the iSCSI initiator via `iscsiadm` as `node.session.err_timeo.abort_timeout`.

* https://github.com/longhorn/longhorn-engine/blob/315faca6b247c2a25b756c331056e5c7a9b981ba/vendor/github.com/longhorn/go-iscsi-helper/iscsi/initiator.go#L48-L58
* https://github.com/open-iscsi/open-iscsi/blob/a0a6ca2bb5b288e2cfd2441229fe307ad0095fcc/etc/iscsid.conf#L147-L150

The time in seconds for the iSCSI initiator to wait for an abort request to complete before giving up and attempting a LUN reset. It may be possible for us to hit this timeout when the disk or network is slow. Even if SOME I/Os are completing (and thus the lower layer timeouts aren't breached), a PARTICULAR I/O may take too long. It can eventually hit `scsiTimeout / SCSI command timer`. Then, the initiator should try to issue an abort (another command-specific operation). If the abort request hits this timeout, the initiator should issue a LUN reset.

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

# Other timeouts

## replacement_timeout

In https://github.com/longhorn/longhorn/issues/8382 we hit a two minute timeout repeatedly by doing the following:
* Write constantly to a volume.
* Kill the instance-manager process group that includes the volume's engine.
* Notice that the writing process is stuck for exactly two minutes before dmesg logs I/O errors and the writing process can continue or terminate.

```
[Wed Apr 17 15:26:51 2024]  connection4:0: detected conn error (1020)
[Wed Apr 17 15:28:54 2024]  session4: session recovery timed out after 120 secs
[Wed Apr 17 15:28:54 2024] sd 5:0:0:1: rejecting I/O to offline device
[Wed Apr 17 15:28:54 2024] I/O error, dev sdc, sector 19395608 op 0x1:(WRITE) flags 0x104000 phys_seg 320 prio class 2
[Wed Apr 17 15:28:54 2024] I/O error, dev sdc, sector 19390488 op 0x1:(WRITE) flags 0x104000 phys_seg 320 prio class 2
[Wed Apr 17 15:28:54 2024] I/O error, dev sdc, sector 19393048 op 0x1:(WRITE) flags 0x104000 phys_seg 320 prio class 2
[Wed Apr 17 15:28:54 2024] I/O error, dev sdc, sector 19385368 op 0x1:(WRITE) flags 0x104000 phys_seg 320 prio class 2
[Wed Apr 17 15:28:54 2024] I/O error, dev sdc, sector 19387928 op 0x1:(WRITE) flags 0x104000 phys_seg 320 prio class 2
[Wed Apr 17 15:28:54 2024] I/O error, dev sdc, sector 19382808 op 0x1:(WRITE) flags 0x104000 phys_seg 320 prio class 2
[Wed Apr 17 15:28:54 2024] I/O error, dev sdc, sector 10485849 op 0x1:(WRITE) flags 0x9800 phys_seg 8 prio class 2
```

This behavior appears to be governed by the default `node.session.err_timeo.replacement_timeout`, which Longhorn does not currently manage.

* https://github.com/open-iscsi/open-iscsi/blob/a0a6ca2bb5b288e2cfd2441229fe307ad0095fcc/etc/iscsid.conf#L118-L126

In the reproducing scenario, all components of the v1 storage stack immediately disappear EXCEPT for the iSCSI initiator. The initiator experiences an immediate connection error with (the no longer running) `tgtd`. It tries for `replacement_timeout` to reestablish a connection, but it is never possible (because the new `tgtd`starts running in a different pod with a different IP address).