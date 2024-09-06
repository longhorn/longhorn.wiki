# Log messages for common issues

Kubernetes version(s): unpatched versions of Kubernetes v1.26-v1.29  
Component: kubelet  
Characteristic message:
```
W1019 01:11:18.316567     967 volume_path_handler_linux.go:62] couldn't find loopback device which takes file descriptor lock. Skip detaching device. device path: "19e41dfe-8cee-40c2-a39b-37c68b01c9a7"
W1019 01:11:18.316582     967 volume_path_handler.go:217] Warning: Unmap skipped because symlink does not exist on the path: /var/lib/kubelet/pods/19e41dfe-8cee-40c2-a39b-37c68b01c9a7/volumeDevices/kubernetes.io~csi/pvc-37461bdd-7133-4111-8fb7-c4ddf8dacca5
E1019 01:11:18.316662     967 nestedpendingoperations.go:348] Operation for "{volumeName:kubernetes.io/csi/driver.longhorn.io^pvc-37461bdd-7133-4111-8fb7-c4ddf8dacca5 podName:19e41dfe-8cee-40c2-a39b-37c68b01c9a7 nodeName:}" failed. No retries permitted until 2023-10-19 01:13:20.316609446 +0000 UTC m=+1883.799156551 (durationBeforeRetry 2m2s). Error: UnmapVolume.UnmapBlockVolume failed for volume "pvc-37461bdd-7133-4111-8fb7-c4ddf8dacca5" (UniqueName: "kubernetes.io/csi/driver.longhorn.io^pvc-37461bdd-7133-4111-8fb7-c4ddf8dacca5") pod "19e41dfe-8cee-40c2-a39b-37c68b01c9a7" (UID: "19e41dfe-8cee-40c2-a39b-37c68b01c9a7") : blkUtil.DetachFileDevice failed. globalUnmapPath:, podUID: 19e41dfe-8cee-40c2-a39b-37c68b01c9a7, bindMount: true: failed to unmap device from map path. mapPath is empty
```
Issues:
- https://github.com/longhorn/longhorn/issues/6919
- https://github.com/longhorn/longhorn/issues/6961

---

Longhorn version(s): potentially any but more prevalent in <v1.5.4 and <v1.6.1  
Component: longhorn-manager  
Characteristic message:
```
2024-04-07T09:31:41.412363359Z time="2024-04-07T09:31:41Z" level=warning msg="Cannot auto salvage volume: no data exists" accessMode=rwx controller=longhorn-volume frontend=blockdev migratable=true node=node-4 owner=node-4 shareEndpoint= shareState= state=detached volume=pvc-f5de3d21-43d9-4a4b-a996-404f53870e92
```
Issues:
- https://github.com/longhorn/longhorn/issues/7425 for older versions of Longhorn
- Not seen recently

---

Longhorn version(s): <v1.5.2, <v1.6.0  
Component: instance-manager  
Characteristic message:
```
<time> time="<time>" level=error msg="failed to prune <snapshot>.img based on <snapshot>.img: file sizes are not
equal and the parent file is larger than the child file"

```
Component: longhorn-manager  
Characteristic message:
```
E<date> <time> 1 engine_controller.go:731] failed to update status for engine <engine>: BUG: The expected size
<small_size> of engine <engine> should not be smaller than the current size <large_size>
```
Issues:
- https://longhorn.io/kb/troubleshooting-unexpected-expansion-leads-to-degradation-or-attach-failure/
- https://github.com/longhorn/longhorn/issues/5709
- https://github.com/longhorn/longhorn/issues/6078
- https://github.com/longhorn/longhorn/issues/6217
- https://github.com/longhorn/longhorn/issues/5845