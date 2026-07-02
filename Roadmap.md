> [!Important]
> The Roadmap presented herein outlines our tentative plans, which are subject to modification based on various factors over time. This document should not be construed as a binding commitment to delivery. Rather, its primary purpose is to provide insight into our intended objectives and strategic direction.
> 
> For tentative planned release schedules, please refer to the milestones page at https://github.com/harvester/harvester/milestones.
>
> Regarding the release cadence, please refer to [Release Cadence](https://github.com/harvester/harvester/wiki/Release-Cadence-%26-Support). 
> In general, there are three minor releases per year, occurring in _**April, August, and December**_.

This page primarily outlines the [upcoming release roadmap](#upcoming-releases) and highlighted items in the [product backlog](#product-backlog). For previous releases, please refer to [[Release History]].

# Upcoming Releases

## Harvester v1.8.1
**ETA:** June 2026 (v1.8.1)
> [!Important]
> 1.8.1 is the prime version and is primarily a bug fix and security patch rollup. See the release notes for details of all issues patched.
* Dependent Component Upgrade
  * K8s - RKE2 v1.35
  * Longhorn - v1.11
  * Rancher - v2.14
  * KubeVirt - v1.7
  * Kube-OVN - v1.15
  * SLE Micro - v6.2
  * CDI - 1.64.0
* [Improvements to default port settings, and ability to whitelist/blacklist](https://github.com/harvester/harvester/issues/5681)

# Planned Release

## Harvester v1.7.2
**ETA:** July (v1.7.2)
> [!Important]
> 1.7.2 is a patch version is a security patch release. See the release notes for details of all issues patched.
* Dependent Component Upgrade
  * K8s - RKE2 v1.34
  * Longhorn - v1.10
  * Rancher - v2.13
  * KubeVirt - v1.6.6
  * Kube-OVN - v1.14
  * SLE Micro - v6.1
  * CDI - 1.64.0

## Harvester v1.9
**ETA:** August 2026 (v1.9.0)
> [!Important]
> The items below are tentatively planned for the release.
* Dependent Component Upgrade
  * K8s - RKE2 v1.36
  * Longhorn - v1.12
  * Rancher - v2.15
  * KubeVirt - v1.8
  * Kube-OVN - v1.16
  * SLE Micro - v6.2
  * CDI - 1.64.0
* [Guest Cluster API (CAPI) provider for Harvester](https://github.com/harvester/harvester/issues/8850)
* [UX/UI for new VM migration tool](https://github.com/harvester/harvester/issues/10417)
* [Harvester MCP server for Rancher Liz integration](https://github.com/harvester/harvester/issues/10373)
* [Support installation with IPv6 addresses](https://github.com/harvester/harvester/issues/9812)
* [Graduate bare-metal container workload support to GA](https://github.com/harvester/harvester/issues/5820)
* [Longhorn v2 data engine integration **Preview**](https://github.com/harvester/harvester/issues/9960)
* [Reduce hardware requirements for installs using 3rd party software for VMs](https://github.com/harvester/harvester/issues/9098)
* [Unified backup and restore interface framework](https://github.com/harvester/harvester/issues/9135)
* Multiple Load Balancer improvements
* [Standardize process for partners/customer to deploy and update extra kernel modules/packages/component images](https://github.com/harvester/harvester/issues/10418)
* [Prevent started VM after cloning or snapshotting](https://github.com/harvester/harvester/issues/10422)
* [Provide identity to running VMs via Kubernetes Service accounts](https://github.com/harvester/harvester/issues/10426)
* [Unattend.xml support for Windows](https://github.com/harvester/harvester/issues/1836)
* [Allow changing the VM's name](https://github.com/harvester/harvester/issues/10423)
* [Install to maintenance mode](https://github.com/harvester/harvester/issues/4424)
* [Show mgmt NICs in the UI, MTU and Interfaces](https://github.com/harvester/harvester/issues/6110)
* [Compliant with CIS Linux security guidelines](https://github.com/harvester/harvester/issues/2392)
* [Support vGPU's with container workloads](https://github.com/harvester/harvester/issues/5321)
* [Improve iSCSI & FC storage setup UX](https://github.com/harvester/harvester/issues/8284)
* [Enhance Hardening guide including CIS and PSA](https://github.com/harvester/harvester/issues/9763)
  
## Harvester v1.10
**ETA:** December 2026 (v1.9.0)
> [!Important]
> The scope has not been finalized yet. The items below are tentatively planned for the release.
* Dependent Component Upgrade
  * K8s - RKE2 v1.37
  * Longhorn - v1.13
  * Rancher - v2.16
  * KubeVirt - v1.9
  * Kube-OVN - v1.17
  * Base OS TBC (SLE Micro v6.2 or SLES 16.1)