* 2024/08/09
  - feat(backup): delete backup in the backupstore asynchronously ([link](https://github.com/longhorn/longhorn/pull/9152), [recording](https://drive.google.com/file/d/1FkpN88OO28MdZjIptdH555oXvyBtLpTq/view?usp=sharing))

* 2024/08/30
  - Topic: [IMPROVEMENT] Avoid "full data transfer" when rebuilding two failed replicas #[9335](https://github.com/longhorn/longhorn/issues/9335)
  - Ticket owner: 
[@Eric Weber](https://suse.slack.com/team/U04UP15JGD8)
  - Conclusion:
    - Three solutions are discussed in the meeting
      - Add an additional option for auto-cleanup-system-generated-snapshot like conditional.  
      - Remember "past names"
      - Heuristic (e.g. they use about the same consumed space) to decide to rename dest snapshot
    - If we want to adopt the first solution, we can combine the snapshot checksum for speeding up the rebuilding without data transfer. However, the system-generated snapshot is currently not hashed because of the inconsistent checksum issue found in #[4531](http://github.com/longhorn/longhorn/issues/4513). We decided to reopen the issue and see if there is any new thought and solution.
    - The third, heuristic. solution is also in our radar if hashing system-generated snapshot is infeasible.
Thanks for raising the issue and joining the discussion.

* 2024/09/13
  - Topic: [FEATURE] Multiple backup stores support  #[5411](https://github.com/longhorn/longhorn/issues/5411)
  - Ticket owner: 
[@James Lu](https://suse.slack.com/team/U03D8ULT201)
  - Conclusion:
    - One BackupVolume CR for one volume from a backup target.
    - A volume can only be backed up to a remote backup target at a time.

* 2024/09/20
    - feat(lep): auto-salvage support for v2 volumes #9486 ([link](https://github.com/longhorn/longhorn/pull/9486), [recording](https://drive.google.com/file/d/1FkpN88OO28MdZjIptdH555oXvyBtLpTq/view))

* 2024/09/27
    - community issues discussion ([recording](https://drive.google.com/file/d/1FkpN88OO28MdZjIptdH555oXvyBtLpTq/view?usp=drive_web&authuser=1))

* 2024/11/7
    - Ticket:  - [BUG] RWX expansion fails. Fail to resize RWX PVC at filesystem resizing step [#9736](https://github.com/longhorn/longhorn/issues/9736)
    - PR with LEP:  https://github.com/longhorn/longhorn/pull/9758
    - Conclusion:  Looks good.  Take out the code path you don't intend to use.