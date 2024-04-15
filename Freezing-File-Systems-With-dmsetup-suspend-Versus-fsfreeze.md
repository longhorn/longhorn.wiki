# Contents

* [Purpose](#purpose)

# Purpose

The goal of https://github.com/longhorn/longhorn/issues/2187 is to find a safe way to freeze a file system before taking a user-requested snapshot. This should help ensure the consistency of the snapshot.
* https://github.com/longhorn/longhorn/issues/2187#issuecomment-2026172943 outlines an approach that ensures we can safely use the `fsfreeze -f` command without accidentally freezing the root file system while taking the snapshot (in the event that the Longhorn volume is unmounted during the process). A previous implementation allowed for this possibility.
* https://github.com/longhorn/longhorn/issues/2187#issuecomment-1714234075 outlines an approach that adds a Device Mapper linear device on top of a Longhorn volume and uses `dmsetup suspend`. `dmsetup suspend` targets a block device, so it is inherently safe from an accidental freeze of the root file system. This approach, while more complicated initially, may also allow future versions of Longhorn to live upgrade v1 volumes into upgraded instance-managers without the need for down time.

The decision was made to pursue the `fsfreeze` in the short term if it could be done safely. While implementing it, we discovered a test case in which a volume failing crashing at the wrong time could strand workload processes in an uninterruptible sleep state. The only resolution to this situation is a full (potentially hard) node reboot. Further investigation also showed that this was possible in the `dmsetup suspend` case as well.

This page serves as a location to document the ongoing investigation into this potential issue.