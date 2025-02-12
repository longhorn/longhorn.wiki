dep-versions: https://github.com/longhorn/dep-versions

```mermaid
classDiagram
      dep-versions <|-- go-spdk-helper
      dep-versions <|-- longhorn-engine
      dep-versions <|-- longhorn-spdk-engine
      dep-versions <|-- longhorn-share-manager
      dep-versions <|-- longhorn-instance-manager
      dep-versions : versions.json
      class go-spdk-helper{
          nvme-cli
          libjson-c-devel
          spdk
      }
      class longhorn-engine{
          liblonghorn
          tgt
      }
      class longhorn-spdk-engine{
          nvme-cli
          libjson-c-devel
          spdk
          go-spdk-helper
      }
      class longhorn-share-manager{
          nfs-ganesha
      }
      class longhorn-instance-manager{ 
          liblonghorn
          tgt
          nvme-cli
          libjson-c-devel
          spdk
          go-spdk-helper
      }
```
