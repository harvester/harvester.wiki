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
* **Action**: Contact _Tim Serong_ to handle the branch creation for these components.

---

## 2. Update Harvester Repo (v1.8 Branch)

Once the `v1.8` branch is created, the following files must be updated to point to the release-specific resources.

### 2.1 UI & Settings (`pkg/settings/settings.go`)
Update the default URLs to the release-specific paths:
* **DefaultDashboardUIURL**: `https://releases.rancher.com/harvester-ui/dashboard/release-harvester-v1.8/index.htm`
* **DefaultUIPluginURL**: `https://releases.rancher.com/harvester-ui/plugin/harvester-release-harvester-v1.7/harvester-latest.umd.min.js`

### 2.2 Dockerfile Dependencies (`package/`)
* **package/Dockerfile**: Update `HARVESTER_UI_VERSION` and `HARVESTER_UI_PLUGIN_BUNDLED_VERSION` to use the UI branch (e.g., `release-harvester-v1.8`).
* **package/upgrade/Dockerfile**: Update the BaseOS image version:
  * `registry.opensuse.org/isv/rancher/harvester/os/v1.8/main/baseos:v1.8`

### 2.3 Build Scripts (`scripts/`)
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
* **harvester/addons**: Update `version_info` to `v1.9.0-dev.0`. (Reference PR: https://github.com/harvester/addons/pull/182)
* **[deploy/charts/harvester](https://github.com/harvester/harvester/tree/master/deploy/charts/harvester)**: Update all chart references used by Harvester to `v1.9.0-dev.0`. (Reference PR: https://github.com/harvester/harvester/pull/9488)
