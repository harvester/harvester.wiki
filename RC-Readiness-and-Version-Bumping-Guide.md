# Creating a New Release Branch (v1.8)

This document describes the process of creating a new milestone, including branching, version bumping, and configuration alignment for both the **Stable Branch** (e.g., `v1.8`) and the **master/main** Branch, which will be used for the next dev version (e.g., v1.9).

---

## Create Stable Branches

Before creating the Release Candidate build (RC-build), ensure the corresponding release branches are created across all relevant repositories.

### Standard Repositories
Create the `v1.8` branch for:
* [harvester/harvester](https://github.com/harvester/harvester)
* [harvester/harvester-installer](https://github.com/harvester/harvester-installer)
* Other component repositories.
  * [harvester/node-disk-manager](https://github.com/harvester/node-disk-manager)
  * [harvester/node-manager](https://github.com/harvester/node-manager)
  * [harvester/load-balancer-harvester](https://github.com/harvester/load-balancer-harvester)
  * [harvester/network-controller-harvester](https://github.com/harvester/network-controller-harvester)
  * [harvester/networkfs-manager](https://github.com/harvester/networkfs-manager)
  * [harvester/seeder](https://github.com/harvester/seeder)
  * [harvester/pcidevices](https://github.com/harvester/pcidevices)
  * [harvester/vm-import-controller](https://github.com/harvester/vm-import-controller)
  * [harvester/eventrouter](https://github.com/harvester/eventrouter)
  * [harvester/terraform-provider-harvester](https://github.com/harvester/terraform-provider-harvester)
  * [harvester/csi-driver-lvm](https://github.com/harvester/csi-driver-lvm)
  * [harvester/vm-dhcp-controller](https://github.com/harvester/vm-dhcp-controller)
  * [harvester/storage-validator](https://github.com/harvester/storage-validator)
  * [harvester/addons](https://github.com/harvester/addons)

### UI Repositories
[harvester/harvester-ui-extension](https://github.com/harvester/harvester-ui-extension) follows a different naming convention. Create:
* `release-harvester-v1.8`

### Charts Repositories
[harvester/charts](https://github.com/harvester/charts) follows a different naming convention and should be based on latest `release` branch. Create:
* `release-v1.8`

### Special Case: OS2 / OBS
* **[harvester/os2](https://github.com/harvester/os2)** and **OBS** (Open Build Service) branching require manual coordination.
* OBS:
  * Create versioned subprojects under https://build.opensuse.org/project/subprojects/isv:Rancher:Harvester:ExtraPackages and https://build.opensuse.org/project/subprojects/isv:Rancher:Harvester:OS, for example:
    * https://build.opensuse.org/project/show/isv:Rancher:Harvester:OS:v1.10
    * https://build.opensuse.org/project/show/isv:Rancher:Harvester:ExtraPackages:v1.10
  * Ensure Project Config and Meta is set correctly for both the above. In general:
    * For ExtraPackages:vX.Y, Project Config should be empty, and project Meta should only list one repo, e.g. sl-micro-6.2 (whereas ExtraPackages:Dev may have several repos for various reasons unrelated to specific releases).
    * For OS:vX.Y, Project Config should be copied from OS:Dev (it will include `BuildEngine: podman` and some `Prefer` and `Substitue` lines), and Project Meta should only list one repo (main), with a `<path project/>` line that refers to the versioned ExtraPackages repo.
    * If in doubt, compare Project Config and Meta for Dev and existing versioned subprojects.
    * If still in doubt, contact _Tim Serong_ who is always happy to answer questions about this stuff.
  * Link all necessary packages from the Dev repos to the new versioned repo, e.g.:
    ```
    > for p in elemental-toolkit fio iotop k9s tcpdump yip yq ; do osc linkpac isv:Rancher:Harvester:ExtraPackages:Dev $p isv:Rancher:Harvester:ExtraPackages:v1.10 ; done
    > for p in baseos baseos-headers ; do osc linkpac isv:Rancher:Harvester:OS:Dev $p isv:Rancher:Harvester:OS:v1.10 ; done
    ```
    This means that if there are changes required (bugs to be fixed, etc.) we can just tweak e.g. Dev/baseos, and it will be picked up automatically by the latest versioned release, without having to go through an extra submit request on OBS.
  * Update baseos and baseos-headers to include a version tag, e.g.:
    * https://build.opensuse.org/package/rdiff/isv:Rancher:Harvester:OS:v1.10/baseos?linkrev=base&rev=2
    * https://build.opensuse.org/package/rdiff/isv:Rancher:Harvester:OS:v1.10/baseos-headers?linkrev=base&rev=2
  * LATER IN THE RELEASE (think: towards the last RC), REMEMBER TO UNLINK ALL THE VERSIONED PACKAGES, e.g.:
    ```
    > for p in elemental-toolkit fio iotop k9s tcpdump yip yq ; do osc detachbranch isv:Rancher:Harvester:ExtraPackages:v1.10 $p ; done
    > for p in baseos baseos-headers ; do osc detachbranch isv:Rancher:Harvester:OS:v1.10 $p ; done
    ```
    This will ensure that if anyone's making changes to Dev packages for the _next_ release, they don't mess up the current one.
* [harvester/os2](https://github.com/harvester/os2)
  * Create a new release branch in [harvester/os2](https://github.com/harvester/os2) (e.g. `harvester-v1.10.x`) and open a PR against that branch to update the container images from dev to the release versions, e.g.: https://github.com/harvester/os2/pull/288
  * Open a PR to update the package diffs, e.g. https://github.com/harvester/os2/pull/289
    * You may also take the opportunity to drop diffs for old/EOL releases
---

## 2. Update Harvester Repo (v1.8 Branch)

Once the `v1.8` branch is created, the following files must be updated to point to the release-specific resources.

### 2.1 UI & Settings (`pkg/settings/settings.go`)
Update the default URLs to the release-specific paths:
* **DefaultDashboardUIURL**:

```diff
- DefaultDashboardUIURL = "https://releases.rancher.com/harvester-ui/dashboard/latest/index.html"
+ DefaultDashboardUIURL = "https://releases.rancher.com/harvester-ui/dashboard/release-harvester-v1.8/index.html"
```

* **DefaultUIPluginURL**:

```diff
- DefaultUIPluginURL = "https://releases.rancher.com/harvester-ui/plugin/harvester-latest/harvester-latest.umd.min.js"
+ DefaultUIPluginURL = "https://releases.rancher.com/harvester-ui/plugin/harvester-release-harvester-v1.8/harvester-release-harvester-v1.8.umd.min.js"
```

### 2.2 Dockerfile Dependencies (`package/`)
* **package/Dockerfile**: Update `HARVESTER_UI_VERSION` and `HARVESTER_UI_PLUGIN_BUNDLED_VERSION` to use the UI branch (e.g., `release-harvester-v1.8`):

```diff
-ENV HARVESTER_UI_VERSION=${HARVESTER_UI_VERSION:-latest}
-ENV HARVESTER_UI_PLUGIN_BUNDLED_VERSION=${HARVESTER_UI_PLUGIN_BUNDLED_VERSION:-latest}
+ENV HARVESTER_UI_VERSION=${HARVESTER_UI_VERSION:-release-harvester-v1.8}
+ENV HARVESTER_UI_PLUGIN_BUNDLED_VERSION=${HARVESTER_UI_PLUGIN_BUNDLED_VERSION:-release-harvester-v1.8}
```

* **package/upgrade/Dockerfile**: Update the BaseOS image version:

```diff
- FROM registry.opensuse.org/isv/rancher/harvester/os/dev/main/baseos:latest as baseos
+ FROM registry.opensuse.org/isv/rancher/harvester/os/v1.8/main/baseos:v1.8
```

### 2.3 Build Scripts (`scripts/`) (v1.8 and older only)
* **scripts/build-iso**: Update `HARVESTER_INSTALLER_REF` to `v1.8`.
* **scripts/generate-addons**: Update `HARVESTER_ADDONS_VERSION` to `v1.8`.

### 2.4 Bump charts version
The release pipeline will help with this action. You can skip it for now.

---

## 3. Update Harvester-Installer Repo (v1.8 Branch)

The installer must be pinned to the release branches of Harvester and its addons to ensure ISO consistency.

### 3.1 Pin Addon Branches
In the following scripts, update the `load_and_source_addon` function to use `v1.8` instead of `main`:
* `scripts/build`
* `scripts/build-bundle`
* `scripts/package-harvester-os`
* `scripts/test`

### 3.2 Pin Harvester Source Branch
Update the `git clone` logic to pull from the `v1.8` branch instead of `master`:
* `scripts/build`
* `scripts/build-bundle`

---

## 4. Dev Branch Version Bump (v1.9.0-dev.0)

After the release branch is stable, the **master/main** branch must be bumped to the next development cycle (e.g., `v1.9.0-dev.0`).

### 4.1 Charts Bumping
* **harvester/charts**: Bump the chart versions to `v1.9.0-dev.0`. (Reference PR: https://github.com/harvester/charts/pull/435)

### 4.2 Addons & Deployments
* v1.8 and older releases only: **harvester/addons**: Update `version_info` to `v1.9.0-dev.0`. (Reference PR: https://github.com/harvester/addons/pull/182)
* v1.9 and newer releases: **[addons/version_info](https://github.com/harvester/harvester/blob/master/addons/version_info)**: Update chart references. (Reference PR: https://github.com/harvester/harvester/pull/12116)
* **[deploy/charts/harvester](https://github.com/harvester/harvester/tree/master/deploy/charts/harvester)**: Update all chart references used by Harvester to `v1.9.0-dev.0`. (Reference PR: https://github.com/harvester/harvester/pull/9488)
