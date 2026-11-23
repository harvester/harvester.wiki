> [!Important]
> The Roadmap presented herein outlines our tentative plans, which are subject to modification based on various factors over time. This document should not be construed as a binding commitment to delivery. Rather, its primary purpose is to provide insight into our intended objectives and strategic direction.
> 
> For tentative planned release schedules, please refer to the milestones page at https://github.com/harvester/harvester/milestones.
>
> Regarding the release cadence, please refer to [Release Cadence](https://github.com/harvester/harvester/wiki/Release-Cadence-%26-Support). 
> In general, there are three minor releases per year, occurring in _**April, August, and December**_.

This page primarily outlines the [upcoming release roadmap](#upcoming-releases) and highlighted items in the [product backlog](#product-backlog). For previous releases, please refer to [[Release History]].

# Upcoming Releases

# Planned Release

## Harvester v1.8

### v1.8.3
**ETA:** Novemember 2026
> [!Important]
> 1.8.3 is a patch and security release.
> 
* Dependent Component Upgrade
  * K8s - RKE2 v1.34
  * Longhorn - v1.11
  * Rancher - v2.14
  * KubeVirt - v1.7
  * Kube-OVN - v1.15
  * SLE Micro - v6.2
  * CDI - 1.64

  
## Harvester v1.10

### v1.10.0
**ETA:** December 2026 (v1.10.0)
> [!Important]
> The items below are tentatively planned for release.

* Dependent Component Upgrade
  * K8s - RKE2 v1.37
  * Longhorn - v1.13
  * Rancher - v2.16
  * KubeVirt - v1.9
  * Kube-OVN - v1.17
  * Base OS TBC (SLE Micro v6.2 or SLES 16.1)
* [Guest Cluster API (CAPI) provider for Harvester](https://github.com/harvester/harvester/issues/8850)
* [Profiling for Upgrades to find areas to optimize](https://github.com/harvester/harvester/issues/10421)
* [Reduce resources required by Longhorn as an install option](https://github.com/harvester/harvester/issues/9098)
* [Resource Health Dashboard](https://github.com/harvester/harvester/issues/8436)
* [Initial Engine for VM Backup/Restore with Third-Party Storage](https://github.com/harvester/harvester/issues/10567)
* [Create the formal procedure for hotfix patch](https://github.com/harvester/harvester/issues/11362)
* [Dual stack IPv4 Family First](https://github.com/harvester/harvester/issues/10637)
