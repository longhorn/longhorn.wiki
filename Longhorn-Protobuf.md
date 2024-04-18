We collect all protobuf files in https://github.com/longhorn/types. Please using the repository to modify protobuf fields.

## Upgrade protoc version

1. When upgrading protoc, also upgrading `PROTOBUF_VER_PY` in [Dockerfile.dapper](https://github.com/longhorn/types/blob/a0d8514936b83b79a037cd158edd6ae729f50590/Dockerfile.dapper#L8C5-L8C20).
2. Upgrade `empty.proto` in [scripts/generate_grpc](https://github.com/longhorn/types/blob/a0d8514936b83b79a037cd158edd6ae729f50590/scripts/generate_grpc#L5-L15).

```
rm ./protobuf/vendor/protobuf/src/google/protobuf
make generate_grpc
```

## Modify protobuf files

Please follow [Proto Best Practices](https://protobuf.dev/programming-guides/dos-donts/) to modify protobuf files. For example, don't update the type of a field, adding a new field with a new tag number, etc.

Currently, we have some legacy package names. For example, [`imrpc.proto`](https://github.com/longhorn/types/blob/a0d8514936b83b79a037cd158edd6ae729f50590/protobuf/imrpc/imrpc.proto#L3-L6) didn't define package name, but [other protobuf files](https://github.com/longhorn/types/blob/a0d8514936b83b79a037cd158edd6ae729f50590/protobuf/imrpc/common.proto#L3) have. We can't change the package name for existent files. However, for new files, please follow the format `<service>rpc` to name a new service. For example, `imrpc` for instance manager, `bimrpc` for backing image manager, etc.

1. If there is new protobuf folder, remember to add it to [`generate_grpc`](https://github.com/longhorn/types/blob/a0d8514936b83b79a037cd158edd6ae729f50590/scripts/generate_grpc#L21).
2. After modifying protobuf files, run `make generate_grpc` to generate go and python files.
3. For longhorn-engine repository, it need python generated files to run integration test, so we have to run [`make sync-grpc-py`](https://github.com/longhorn/longhorn-engine/blob/master/scripts/sync-grpc-py) in longhorn-engine repository.