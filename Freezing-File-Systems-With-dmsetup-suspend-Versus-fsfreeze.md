# Contents

* [Purpose](#purpose)
* [Kernel code executed by either command](#kernel-code-executed-by-either-command)
* [Other investigation questions](#other-investigation-topics)
  * [Does dmsetup suspend freeze all file systems on a block device?](#does-dmsetup-suspend-freeze-all-file-systems-on-a-block-device?)

# Purpose

The goal of https://github.com/longhorn/longhorn/issues/2187 is to find a safe way to freeze a file system before taking a user-requested snapshot. This should help ensure the consistency of the snapshot.
* https://github.com/longhorn/longhorn/issues/2187#issuecomment-2026172943 outlines an approach that ensures we can safely use the `fsfreeze -f` command without accidentally freezing the root file system while taking the snapshot (in the event that the Longhorn volume is unmounted during the process). A previous implementation allowed for this possibility.
* https://github.com/longhorn/longhorn/issues/2187#issuecomment-1714234075 outlines an approach that adds a Device Mapper linear device on top of a Longhorn volume and uses `dmsetup suspend`. `dmsetup suspend` targets a block device, so it is inherently safe from an accidental freeze of the root file system. This approach, while more complicated initially, may also allow future versions of Longhorn to live upgrade v1 volumes into upgraded instance-managers without the need for down time.

The decision was made to pursue the `fsfreeze` in the short term if it could be done safely. While implementing it, we discovered a test case in which a volume failing crashing at the wrong time could strand workload processes in an uninterruptible sleep state. The only resolution to this situation is a full (potentially hard) node reboot. Further investigation also showed that this was possible in the `dmsetup suspend` case as well.

This page serves as a location to document the ongoing investigation into this potential issue.

# Kernel code executed by either command

## Test methodology

1. Create a simple Longhorn volume with one replica and one engine inside a container.

```
# Use docker.
docker run --privileged -v /:/host --rm --net host --name test longhornio/longhorn-engine:master-head launch-simple-longhorn test 10g tgt-blockdev

# Or, use nerdctl.
nerdctl run --privileged -v /:/host --rm --net host --name test longhornio/longhorn-engine:master-head launch-simple-longhorn test 10g tgt-blockdev
```

2. Create an ext4 or xfs file system on the volume.
3. Mount the volume to `/mnt/test`.
4. Use dd on a loop to keep up a stream of constant writes to a file on the file system. (Unnecessary in this section, but done for consistency.)

```
while true; do dd of=/mnt/test/file if=/dev/urandom bs=16M; done
```

5. Optional, use [strace](https://man7.org/linux/man-pages/man1/strace.1.html) to monitor system calls as either command executes.
5. Use [trace-cmd](https://man7.org/linux/man-pages/man1/trace-cmd.1.html) as a frontend to the kernel's builtin ftrace tracer to monitor kernel function calls as either command executes.

## Similarities

At the outset of this investigation, we assumed that `dmsetup suspend` and `fsfreeze -f` were fundamentally different operations that had similar effects (flushing I/O and ensuring no additional writes could reach the volume until reversed). However, where file system interactions are concerned, the two commands execute the same kernel code.

### dmsetup suspend

TODO

### fsfreeze -f

TODO

# Other investigation questions

## Does dmsetup suspend freeze all file systems on a block device?