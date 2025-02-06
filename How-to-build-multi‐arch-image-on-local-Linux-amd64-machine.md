# How to build multi-arch image on local Linux amd64 machine

This is an example for building longhorn-manager 

## Prerequisite:

1. Install QEMU https://docs.docker.com/build/building/multi-platform/#install-qemu-manually
1. Make sure buildx is installed https://docs.docker.com/build/concepts/overview/#buildx
1. Create a new builder driver which can build multi-arch builds `docker buildx create --name container-builder --driver docker-container --bootstrap`

## Steps:

1. build binary
   ```
   make build package
   ```
1. copy binary to `package/`
   ```
   cp -r bin package/
   ```
1. build and push multi-arch images
   ```
   docker buildx build --builder container-builder --push --platform linux/amd64,linux/arm64 --tag phanle1010/longhorn-manager:v1.8.0-10303-multiarch -f package/Dockerfile .
   ```