> [!Important]
> The Roadmap presented herein outlines our tentative plans, which are subject to modification based on various factors over time. This document should not be construed as a binding commitment to delivery. Rather, its primary purpose is to provide insight into our intended objectives and strategic direction.
> 
> For tentative planned release schedules, please refer to the milestones page at https://github.com/harvester/harvester/milestones.
>
> Regarding the release cadence, please refer to [Release Cadence](https://github.com/harvester/harvester/wiki/Release-Cadence-%26-Support). 
> In general, there are three minor releases per year, occurring in _**April, August, and December**_.

This page primarily outlines the [upcoming release roadmap](#upcoming-releases) and highlighted items in the [product backlog](#product-backlog). For previous releases, please refer to [[Release History]].

# Upcoming Releases

## Harvester v1.7.3
* Dependent Component Upgrade
  * K8s - RKE2 v1.34
  * Longhorn - v1.10
  * Rancher - v2.13
  * KubeVirt - v1.6
  * Kube-OVN - v1.14
  * SLE Micro - v6.1
  * CDI - 1.64.0

## Harvester v1.8.2
* Dependent Component Upgrade
  * K8s - RKE2 v1.35
  * Longhorn - v1.11
  * Rancher - v2.14
  * KubeVirt - v1.7.4
  * Kube-OVN - v1.15
  * SLE Micro - v6.2
  * CDI - 1.64.0

# Planned Release

## Harvester v1.9

### v1.9.1
**ETA:** August 2026 (v1.9.0)
> [!Important]
> The items below are tentatively planned for release.
> 
* Dependent Component Upgrade
  * K8s - RKE2 v1.36
  * Longhorn - v1.12
  * Rancher - v2.15
  * KubeVirt - v1.8
  * Kube-OVN - v1.16
  * SLE Micro - v6.2
  * CDI - 1.64.0
* [UX/UI for new VM migration tool](https://github.com/harvester/harvester/issues/10417)
* [Longhorn v2 data engine integration **Preview**](https://github.com/harvester/harvester/issues/9960)
* [Unified backup and restore interface framework](https://github.com/harvester/harvester/issues/9135)
* [Standardize process for partners/customer to deploy and update extra kernel modules/packages/component images](https://github.com/harvester/harvester/issues/10418)
* [Prevent started VM after cloning or snapshotting](https://github.com/harvester/harvester/issues/10422)
* [Provide identity to running VMs via Kubernetes Service accounts](https://github.com/harvester/harvester/issues/10426)
* [Unattend.xml support for Windows](https://github.com/harvester/harvester/issues/1836)
* [Allow changing the VM's name](https://github.com/harvester/harvester/issues/10423)
* [Install to maintenance mode](https://github.com/harvester/harvester/issues/4424)
* [Show mgmt NICs in the UI, MTU and Interfaces](https://github.com/harvester/harvester/issues/6110)
* [Support vGPU's with container workloads](https://github.com/harvester/harvester/issues/5321)
* [Support load balancers on non-management interfaces for guest clusters](https://github.com/harvester/harvester/issues/5486)
* [Support provisioning of guest clusters on Harvester VMs attached to overlay networks](https://github.com/harvester/harvester/issues/9682)

### v1.9.1
**ETA:** Octobor 2026
> [!Important]
> The items below are tentatively planned for release.
> 
* Dependent Component Upgrade
  * K8s - RKE2 v1.36
  * Longhorn - v1.12
  * Rancher - v2.15
  * KubeVirt - v1.8
  * Kube-OVN - v1.16
  * SLE Micro - v6.2
  * CDI - 1.64.0
* [Harvester MCP server for Rancher Liz integration](https://github.com/harvester/harvester/issues/10373)
* [Graduate bare-metal container workload support to GA](https://github.com/harvester/harvester/issues/5820)
* [LVM CSI driver - GA](https://github.com/harvester/harvester/issues/10564)
* [Virtual Machine Auto Balance (descheduler) GA](https://github.com/harvester/harvester/issues/10779)
  
## Harvester v1.10

### v1.10.0
**ETA:** December 2026 (v1.10.0)
> [!Important]
> The scope has not been finalized yet. The items below are tentatively planned for release.
* Dependent Component Upgrade
  * K8s - RKE2 v1.37
  * Longhorn - v1.13
  * Rancher - v2.16
  * KubeVirt - v1.9
  * Kube-OVN - v1.17
  * Base OS TBC (SLE Micro v6.2 or SLES 16.1)
* [Guest Cluster API (CAPI) provider for Harvester](https://github.com/harvester/harvester/issues/8850)
* [Support installation with IPv6 addresses](https://github.com/harvester/harvester/issues/9812)
* [Reduce hardware requirements for installs using 3rd party software for VMs](https://github.com/harvester/harvester/issues/9098)
* Multiple Load Balancer improvements
* [Improve iSCSI & FC storage setup UX](https://github.com/harvester/harvester/issues/8284)
