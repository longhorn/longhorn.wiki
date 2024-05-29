# Purpose

We are working on some tooling that can automatically identify known issues by looking for "signatures" in a support bundle. Until there is a better place for it, we can maintain the list of signatures on this page.

# List of "signatures"

* https://github.com/longhorn/longhorn/issues/7994
  * `setting/current-longhorn-version.value` >= `1.5.0`
  * `volume/VOLUME_NAME/status.pendingNodeID` != `""`
  * `volume/VOLUME_NAME` will likely not be able to attach.