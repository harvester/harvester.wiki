# Getting Started Guide

## Preparation

You need a Linux box with common development software installed. The following are needed:

- bash
- make
- docker
- git

## Build Harvester executables

- Clone the harvester repo
    
    ```bash
    git clone https://github.com/harvester/harvester
    ```
    
- Build executables
    
    ```bash
    cd harvester
    make build
    
    # installer, only for the master branch and stable branches >= v1.9
    make build-installer
    ```
    
    This creates major harvester executables under the `./bin` directory.
    
    ```
    ls ./bin
    harvester  harvester-installer  harvester-webhook  upgrade-helper
    ```
    

## Build Harvester images

In general, harvester images that contain the executable from the previous step are what you need to run the software in Kubernetes.

- Build Harvester images
    
    ```
    make package-all 
    ```
    
    This runs the previous build step and packages the executable to some images:
    
    - `rancher/harvester`: Harvester backend and controller
    - `rancher/harvester-webhook`: Harvester Webhook service
    - `rancher/harvester-upgrade`: The image used during an upgrade
    
    Image tags depend on the current checkout branch and git repo state.
    
- Push Harvester images
    
    Usually, you need to push the images to a registry for development use. You can push the images to Docker Hub or a local private registry:
    
    ```
    # Assume your own Dockerhub repo is `user`
    # First ensure you already logged in to Dockerhub
    # Run the following command to build and push images in one shot
    
    REPO=user PUSH=true make package-all
    
    # Or you have a local private registry at 192.168.0.100:5000
    # Ensure your have proper `insecure-registries` setting in the /etc/docker/daemon.json file first
    # Run the following command
    
    REPO=192.168.0.100:5000/rancher PUSH=true make package-all
    ```
    

## Build Harvester Installation ISO

A Harvester installation ISO is a boot medium that contains everything to install Harvester with an Internet connection.

- Build and push images. You need a registry for storing Harvester images. Check the previous step for more information.
    
    ```
    # Assume you have a local registry 192.168.0.100:5000
    # Build and push image with:
    
    REPO=192.168.0.100:5000/rancher PUSH=true make package-all
    ```
    
- Build the ISO
    
    ```
    REPO=192.168.2.133:5000/rancher PUSH=true make build-iso
    ```
    
- This creates Harvester ISOs and other artifacts under the `./dist/artifacts` directory.
    
    ```
    $ ls dist/artifacts -1
    harvester-30d85ee3-amd64.iso         <-- The [installation ISO](https://docs.harvesterhci.io/v1.8/install/index)
    harvester-30d85ee3-amd64-net-install.iso 
    harvester-30d85ee3-amd64.sha512
    harvester-30d85ee3-initrd-amd64
    harvester-30d85ee3-rootfs-amd64.squashfs
    harvester-30d85ee3-vmlinuz-amd64
    harvester-images-list-amd64.txt
    image-lists-amd64.tar.gz
    ```
    
    You can then boot the installation ISO or perform PXE installation with other artifacts by [following the doc](https://docs.harvesterhci.io/v1.8/install/pxe-boot-install).
    

## Speed up the ISO Builds

Building an ISO takes time. Because a Harvester installation ISO contains all required container images, the underlying Kubernetes distribution (RKE2), and the OS. There are some tips to make the builds faster.

### For master branch and stable branches ≥ v1.9

tl;dr, you can speed up ISO builds with the command:

```
# first push images

REPO=192.168.2.133:5000/rancher PUSH=true make package-all 

# build ISO

DISABLE_BUILD_NET_INSTALL_ISO=true \
MK_IMAGE_CACHE_VERIFY=0 \
USE_LOCAL_IMAGES=master-head \
REPO=192.168.2.133:5000/rancher PUSH=true \
make build-iso
```

The following paragraph explains the above environments in more detail.

- Disable network installation ISO
    - You can skip the `harvester-*-net-install.iso` by setting the `DISABLE_BUILD_NET_INSTALL_ISO` environment variable to `true`
- Use a local HTTP server that hosts RKE2 artifacts
    - You can ask the build script to download RKE2 artifact from a local HTTP server by setting the `RKE2_IMAGE_REPO` environment variable:
        
        ```
        # RKE2_IMAGE_REPO is default to: https://github.com/rancher/rke2/releases/download/
        
        # Mirror RKE2 artifacts to your local HTTP server before building the ISO
        # The URL should contain required RKE2 artifacts ordered as the structure:
        #
        # ├── v1.34.7+rke2r1
        # │   ├── rke2-images-harvester.linux-amd64.tar.zst
        # │   ├── rke2-images-harvester.linux-amd64.txt
        # │   ├── rke2-images.linux-amd64.tar.zst
        # │   ├── rke2-images.linux-amd64.txt
        # │   ├── rke2-images-multus.linux-amd64.txt
        # │   └── sha256sum-amd64.txt
        # ├── v1.35.2+rke2r1
        # │   ├── rke2-images-harvester.linux-amd64.tar.zst
        # │   ├── rke2-images-harvester.linux-amd64.txt
        # │   ├── rke2-images.linux-amd64.tar.zst
        # │   ├── rke2-images.linux-amd64.tar.zst.1
        # │   ├── rke2-images.linux-amd64.txt
        # │   ├── rke2-images-multus.linux-amd64.txt
        
        # build the ISO
        RKE2_IMAGE_REPO=http://192.168.2.100/harvester/rke2/ make build-iso
        ```
        
        In general, this hack is not needed because we can cache RKE2 artifacts with a named volume.
        
- Use a named volume to cache image tarballs. This is enabled by default.
    - Harvester images and dependency images are packaged in zstd-compressed tarballs. In most development scenario, dependency are not changed.
    - We introduce a cache mechanism in `v1.9` that cache image tarballs from image-list files’s contents. For example, Rancher images are listed in [the file](https://github.com/harvester/harvester/blob/master/scripts/images/rancher-images.txt). If the file doesn’t change, we don’t need to re-pull all Rancher images, save them from Docker daemon, and compress them to a zstd tarball again.
    - The cache mechanism is controlled by the [following environment variables](https://github.com/harvester/harvester/blob/eec2869de8c9b83a289786b23d057dc324fce481/Makefile#L55-L65):
        - `MK_IMAGE_CACHE_BYPASS` : set to `1` to disable the cache. This is not set by default (Cache is always **enabled.**)
        - `MK_IMAGE_CACHE_VERIFY` : set to `0` to disable cache checksum verification. This is set to 1 by default.
        - `MK_IMAGE_CACHE_MAX_ITEMS` : max cached entries per category. For each category, the cache volume will store up to `N` tarballs. For example, if you have 5 different rancher image lists, 5 different corresponding tarballs will be cached. If you change the list again, the oldest tarball stored in the cache will be purged. This is set to 5 by default.
    - Cache utilities
        - The cached tarballs are stored in a named volume (`harvester-image-cache-$(MK_REPO_ID)`)
        - You can clean all tarballs with the command
            
            ```
            make image-cache-clean
            ```
            
        - You can use these shortcut to examine the cache files:
            
            ```
            # dump cache state
            make image-cache-show
            
            # attach the named volume and bring up the shell
            # mount cached volume under /image-caches
            make image-cache-debug
            ```
            
- Use local-available `:master-head` images
    - For master branch, we have many dependency images using the `master-head` tag, these images are already re-pulled when building an ISO. This is intentional, because dependency might change very often. If you don’t care about the change and want to skip the pulling if a corresponding image already exists, you can set `USE_LOCAL_IMAGES` variable to `master-head` . Next time, if the build script finds there is already an `rancher/harvester-network-controller:master-head` image exists, it will simply reuse and package it.
    - If you are a component owner and want to test your component integration, you must not use this feature.

### For stable branches before v1.9

Check [[Speed up Harvester ISO build]].