# Getting Started Guide

## Prerequisites

You need a Linux machine with the following tools installed:

- bash
- make
- docker
- git

## Build Harvester Executables

```bash
git clone https://github.com/harvester/harvester
cd harvester
make build

# master branch and stable branches >= v1.9 only
make build-installer
```

Binaries are placed under `./bin`:

```
ls ./bin
harvester  harvester-installer  harvester-webhook  upgrade-helper
```

## Build Harvester Images

Harvester runs in Kubernetes, so you need container images built from the executables above.

```bash
make package-all
```

This builds and packages the executables into the following images:

- `rancher/harvester` — backend and controller
- `rancher/harvester-webhook` — webhook service
- `rancher/harvester-upgrade` — used during upgrades

Image tags reflect the current branch and git state.

### Push Images

Push images to Docker Hub or a local private registry for development use:

```bash
# Docker Hub — ensure you are already logged in
REPO=user PUSH=true make package-all

# Local private registry — ensure insecure-registries is configured in /etc/docker/daemon.json
REPO=192.168.0.100:5000/rancher PUSH=true make package-all
```

## Build the Installation ISO

A Harvester installation ISO is a bootable medium containing everything needed to install Harvester.

1. Build and push images to a registry (see the previous section):

   ```bash
   REPO=192.168.0.100:5000/rancher PUSH=true make package-all
   ```

2. Build the ISO:

   ```bash
   REPO=192.168.2.133:5000/rancher PUSH=true make build-iso
   ```

Artifacts are placed under `./dist/artifacts`:

```
$ ls -1 dist/artifacts
harvester-30d85ee3-amd64.iso              # installation ISO
harvester-30d85ee3-amd64-net-install.iso
harvester-30d85ee3-amd64.sha512
harvester-30d85ee3-initrd-amd64
harvester-30d85ee3-rootfs-amd64.squashfs
harvester-30d85ee3-vmlinuz-amd64
harvester-images-list-amd64.txt
image-lists-amd64.tar.gz
```

Boot the installation ISO directly, or use the other artifacts for PXE installation ([see the docs](https://docs.harvesterhci.io/v1.8/install/pxe-boot-install)).

## Speed Up ISO Builds

ISO builds are slow because they bundle all required container images, RKE2, and the OS. The following tips help.

### Master branch and stable branches ≥ v1.9

Quick command:

```bash
# Push images first
REPO=192.168.0.100:5000/rancher PUSH=true make package-all

# Build ISO with all speedups enabled
DISABLE_BUILD_NET_INSTALL_ISO=true \
MK_IMAGE_CACHE_VERIFY=0 \
USE_LOCAL_IMAGES=master-head \
REPO=192.168.0.100:5000/rancher PUSH=true \
make build-iso
```

The variables above are explained below.

**Skip the net-install ISO**

Set `DISABLE_BUILD_NET_INSTALL_ISO=true` to skip building `harvester-*-net-install.iso`.

**Use a local HTTP mirror for RKE2 artifacts**

By default, RKE2 artifacts are downloaded from GitHub. Point `RKE2_IMAGE_REPO` to a local mirror to avoid that:

```bash
# Mirror the required RKE2 artifacts locally first.
# The directory layout must match:
#
# ├── v1.34.7+rke2r1
# │   ├── rke2-images-harvester.linux-amd64.tar.zst
# │   ├── rke2-images-harvester.linux-amd64.txt
# │   ├── rke2-images.linux-amd64.tar.zst
# │   ├── rke2-images.linux-amd64.txt
# │   ├── rke2-images-multus.linux-amd64.txt
# │   └── sha256sum-amd64.txt
# └── v1.35.2+rke2r1
#     └── ...

RKE2_IMAGE_REPO=http://192.168.2.100/harvester/rke2/ make build-iso
```

In practice this is rarely needed, since RKE2 artifacts are cached in a named Docker volume by default.

**Image tarball cache** (enabled by default)

Dependency images are packaged as zstd-compressed tarballs. Since dependencies rarely change between builds, Harvester v1.9 introduced a cache keyed on image-list file contents. For example, if [rancher-images.txt](https://github.com/harvester/harvester/blob/master/scripts/images/rancher-images.txt) hasn't changed, the existing tarball is reused instead of re-pulling, re-saving, and re-compressing.

The cache is [controlled by these environment variables](https://github.com/harvester/harvester/blob/eec2869de8c9b83a289786b23d057dc324fce481/Makefile#L55-L65):

| Variable | Default | Description |
|---|---|---|
| `MK_IMAGE_CACHE_BYPASS` | unset (cache **on**) | Set to `1` to disable the cache entirely |
| `MK_IMAGE_CACHE_VERIFY` | `1` | Set to `0` to skip checksum verification |
| `MK_IMAGE_CACHE_MAX_ITEMS` | `5` | Max cached tarballs per category; oldest is evicted when exceeded |

Tarballs are stored in a named volume (`harvester-image-cache-$(MK_REPO_ID)`). Useful cache commands:

```bash
make image-cache-clean   # delete all cached tarballs
make image-cache-show    # print cache state
make image-cache-debug   # open a shell with the cache volume mounted at /image-caches
```

For more details, check the [design doc](https://github.com/bk201/harvester/blob/wip-buildx-installer-doc/kf/iso-build.md#7-image-cache-management) here.

**Reuse locally available `:master-head` images**

On the master branch, many dependency images use the `master-head` tag and are re-pulled on every ISO build by design, since they can change frequently. If you don't need the latest version, set `USE_LOCAL_IMAGES=master-head` to skip pulling and reuse any locally present image with that tag instead.

> **Note:** Do not use this when testing your own component changes — you need the pull to pick up the image you pushed.

### Stable branches before v1.9


Check [[Speed up Harvester ISO build]].