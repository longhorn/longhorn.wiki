# Contents

* [Purpose](#purpose)
* [Kernel code executed by either command](#kernel-code-executed-by-either-command)
* [Other investigation questions](#other-investigation-topics)
  * [Does dmsetup suspend freeze all file systems on a block device?](#does-dmsetup-suspend-freeze-all-file-systems-on-a-block-device)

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
6. Use [trace-cmd](https://man7.org/linux/man-pages/man1/trace-cmd.1.html) as a frontend to the kernel's builtin ftrace tracer to monitor kernel function calls as either command executes.

## Similarities

At the outset of this investigation, we assumed that `dmsetup suspend` and `fsfreeze -f` were fundamentally different operations that had similar effects (flushing I/O and ensuring no additional writes could reach the volume until reversed). However, where file system interactions are concerned, the two commands execute the same kernel code.

### dmsetup suspend

TODO

### fsfreeze -f

TODO

# Other investigation questions

## Does dmsetup suspend freeze all file systems on a block device?

### Quick answer

No. `dmsetup suspend` only freezes a file system if it is on the "root partition". If a Longhorn volume is partitioned and `dmsetup suspend` is aimed at the volume itself (e.g. `/dev/mapper/volume` or `/dev/dm-0`), `dmsetup suspend` does not freeze file systems on the partitions.

### Test methodology

1. Create a simple Longhorn volume with one replica and one engine inside a container.

```
# Use docker.
docker run --privileged -v /:/host --rm --net host --name test longhornio/longhorn-engine:master-head launch-simple-longhorn test 10g tgt-blockdev

# Or, use nerdctl.
nerdctl run --privileged -v /:/host --rm --net host --name test longhornio/longhorn-engine:master-head launch-simple-longhorn test 10g tgt-blockdev
```

2. Create two partitions on the volume.
3. Create an ext4 file system on one parition and an xfs file system on the other.

```
[root@eweber-engine-test eweber]# fdisk -l /dev/mapper/test
Disk /dev/mapper/test: 10 GiB, 10737418240 bytes, 20971520 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: dos
Disk identifier: 0xf309a5c4

Device            Boot   Start      End Sectors Size Id Type
/dev/mapper/test1         2048  8390655 8388608   4G 83 Linux
/dev/mapper/test2      8390656 16779263 8388608   4G 83 Linux

[root@eweber-engine-test eweber]# kpartx -a /dev/mapper/test 
```
4. Mount the partitions to `/mnt/partition-1` and /mnt/partition-2`.

```
[root@eweber-engine-test eweber]# mount /dev/mapper/test1 /mnt/partition-1
[root@eweber-engine-test eweber]# mount /dev/mapper/test2 /mnt/partition-2
```

5. Use [trace-cmd](https://man7.org/linux/man-pages/man1/trace-cmd.1.html) as a frontend to the kernel's builtin ftrace tracer to monitor kernel function calls as either command executes.

### Results

`dmsetup suspend` does not find an active superblock to freeze. If it did, we would see a call to `freeze_super` after `get_active_super`.

```
[root@eweber-engine-test eweber]# trace-cmd stream -g freeze_bdev --max-graph-depth 2 -p function_graph dmsetup suspend /dev/mapper/test
  plugin 'function_graph'
           <...>-48125 [000]    0.17713285524674: funcgraph_entry:                   |  freeze_bdev() {
           <...>-48125 [000]    0.17713285525945: funcgraph_entry:        0.642 us   |    mutex_lock();
           <...>-48125 [000]    0.17713285527105: funcgraph_entry:        9.421 us   |    get_active_super();
           <...>-48125 [000]    0.17713285536857: funcgraph_entry:        3.139 us   |    filemap_write_and_wait_range();
           <...>-48125 [000]    0.17713285540231: funcgraph_entry:        0.216 us   |    mutex_unlock();
           <...>-48125 [000]    0.17713285540667: funcgraph_exit:       + 17.550 us  |  }
```

On the other hand, `dmsetup suspend` DOES freeze a file system if directed at that file system's partition.

```
[root@eweber-engine-test eweber]# trace-cmd stream -g freeze_bdev --max-graph-depth 2 -p function_graph dmsetup suspend /dev/mapper/test1
  plugin 'function_graph'
           <...>-56194 [002]    0.20142737856666: funcgraph_entry:                   |  freeze_bdev() {
           <...>-56194 [002]    0.20142737858840: funcgraph_entry:        1.075 us   |    mutex_lock();
           <...>-56194 [002]    0.20142737860564: funcgraph_entry:      + 11.694 us  |    get_active_super();
           <...>-56194 [002]    0.20142737873097: funcgraph_entry:      # 41062.640 us |    freeze_super();
           <...>-56194 [002]    0.20142778939215: funcgraph_entry:        0.750 us   |    deactivate_super();
           <...>-56194 [002]    0.20142778940296: funcgraph_entry:        4.560 us   |    filemap_write_and_wait_range();
           <...>-56194 [002]    0.20142778945199: funcgraph_entry:        0.360 us   |    mutex_unlock();
           <...>-56194 [002]    0.20142778945802: funcgraph_exit:       # 41091.056 us |  }
```