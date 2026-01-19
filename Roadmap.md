> [!Important]
> The Roadmap presented herein outlines our tentative plans, which are subject to modification based on various factors over time. This document should not be construed as a binding commitment to delivery. Rather, its primary purpose is to provide insight into our intended objectives and strategic direction.
> 
> For tentative planned release schedules, please refer to the milestones page at https://github.com/harvester/harvester/milestones.
>
> Regarding the release cadence, please refer to [Release Cadence](https://github.com/harvester/harvester/wiki/Release-Cadence-%26-Support). 
> In general, there are three minor releases per year, occurring in _**April, August, and December**_.

This page primarily outlines the [upcoming release roadmap](#upcoming-releases) and highlighted items in the [product backlog](#product-backlog). For previous releases, please refer to [[Release History]].

# Upcoming Releases

## Harvester v1.7.1
**ETA:** Feburay 2025
> [!Important]
> The scope has not been finalized yet. The items below are tentatively planned for the release.
* Dependent Component Upgrade
  * K8s - RKE2 v1.34
  * Longhorn - v1.10
  * Rancher - v2.13
  * KubeVirt - v1.6
  * Kube-OVN - v1.14
  * SLE Micro - v6.1
  * CDI -v1.62

## Harvester v1.8.0
**ETA:** April 2025
> [!Important]
> The scope has not been finalized yet. The items below are tentatively planned for the release.
* Dependent Component Upgrade
  * K8s - RKE2 v1.35
  * Longhorn - v1.11
  * Rancher - v2.14
  * KubeVirt - v1.7
  * Kube-OVN - v1.15
  * SLE Micro - v6.2
  * CDI
* [New Upgrade Manager](https://github.com/harvester/harvester/issues/7112)
* [Bump base OS to SL Micro 6.2](https://github.com/harvester/harvester/issues/9342)
* [Storage Migration to live migrate VMs to different storage provider](https://github.com/harvester/harvester/issues/8285)
* [Reduce Longhorn resource reservations when using 3rd party storage](https://github.com/harvester/harvester/issues/7867)
* [Hotplug for CD-ROM](https://github.com/harvester/harvester/issues/8283)
* [Protect Workload Uptimes With Probes, Watchdog And Disruption Budget](https://github.com/harvester/harvester/issues/9523)
* [Pod Security Admission (PSA) Integration](https://github.com/harvester/harvester/issues/8196)
* [Backup and restore through harvester-csi-driver in guest cluster](https://github.com/harvester/harvester/issues/2661)
* [Notify User List of VMs Pending Restart](https://github.com/harvester/harvester/issues/8411)
* [CPU Masking for VM Live Migration](https://github.com/harvester/harvester/issues/3015)
* [UI for VPC network topology](https://github.com/harvester/harvester/issues/9748)
* [Add more Harvester RBAC roles in Rancher](https://github.com/harvester/harvester/issues/7909)
* [Load balancers on non-management interfaces for guest clusters](https://github.com/harvester/harvester/issues/5486)
* [Improvements to default port settings, and abilty to whitelist/blacklist](https://github.com/harvester/harvester/issues/5681)
* [Terraform: support reserved memory settings](https://github.com/harvester/harvester/issues/5764)


# Planned Release

## Harvester v1.9.0
**ETA:** August 2026
> [!Important]
> The scope has not been finalized yet. The items below are tentatively planned for the release.
* Dependent Component Upgrade
  * K8s - RKE2 v1.36
  * Longhorn - v1.12
  * Rancher - v2.15
  * KubeVirt - v1.8
  * SLE Micro - v6.2