## Purpose
- one place to track ongoing status of experimental features 
- ensure all experimental features are quickly transitioned to GA, or backed-out (deprecated) appropriately
- offer transparency on the process and progress

## Description
**General Availability (GA)**: used to designate a feature is ready. 

**Experimental**: a way to release a feature earlier than normal.  This can be for several reasons such as:
- the feature itself is ready, but there may still be known incompatibilities with other features or products
- users are exposed early so feedback can be incorporated
- QA automation isn't complete
- dependency on upstream components which aren't themselves GA

In general, experimental features will document the criteria required to move it to GA before being included.  We expect to go from Experimental to Generally Available (GA) in one release cycle.  In exceptional circumstances we can also step through a Technical Preview (tech preview) if additional validation is required between releases.

We do not recommend that experimental features are used in production environments as they are not complete, may change substantially before completion, or can be deprecated/removed without warning.

"Supported" is not a term used for GA features, as customer support is provided via SUSE Virtualization's implementation.

## Current Experimental Features

| Category | Feature | Version Introduced | Current Status | Target for GA |
| :--- | :--- | :---: | :---: | :---: |
| Host | [Upgrade Manager (v2)](https://docs.harvesterhci.io/v1.8/advanced/addons/upgrade-manager) | 1.8.0 | Experimental | 1.10, default in 1.11 |
| | [Virtual Machine Auto Balance](https://docs.harvesterhci.io/v1.8/advanced/addons/virtual-machine-auto-balance/) | 1.7.0 | Experimental | [1.9.1](https://github.com/harvester/harvester/issues/10779)|
| | [Seeder](https://docs.harvesterhci.io/v1.8/advanced/addons/seeder) | 1.4 or before | Experimental | [1.9.1](https://github.com/harvester/harvester/issues/10649)|
| | Baremetal container workloads | | Experimental | [1.9.0](https://github.com/harvester/harvester/issues/5820) |
| Rancher Integration | [Rancher as a vCluster](https://docs.harvesterhci.io/v1.4/advanced/addons/rancher-vcluster/) | 1.4 or before | Experimental | 
| | [Fleet Support](https://docs.harvesterhci.io/v1.8/rancher/rancher-integration/#fleet-support-experimental) | 1.3.0 | Experimental |
| | [SUSE Observability Agent ](https://docs.harvesterhci.io/v1.8/advanced/addons/suse-observability-agent)| 1.8.0 | Experimental | 
| Cloud Provider | Deploying to the RKE2 custom cluster ​ | | Experimental | 
| | K3s node driver | 1.4 or before | Tech Preview | 
| Storage | [LVM CSI (Local Storage)](https://docs.harvesterhci.io/v1.8/advanced/addons/lvm-local-storage) | 1.4 or before | Experimental | [1.9.1](https://github.com/harvester/harvester/issues/10564) |
| | auto-disk-provision-paths | | Experimental | 
| | [Longhorn v2 Data Engine](https://docs.harvesterhci.io/v1.8/advanced/longhorn-v2) | | Experimental | [1.9 as Preview](https://github.com/harvester/harvester/issues/9960), [1.10 as GA](https://github.com/harvester/harvester/issues/11270) |
| Networking | [Managed DHCP](https://docs.harvesterhci.io/v1.8/advanced/addons/managed-dhcp) | 1.4 or before | Experimental | [Preview](https://github.com/harvester/harvester/issues/6746) and [GA](https://github.com/harvester/harvester/issues/5822)
| | [Advanced Networking (Kube-OVN)](https://docs.harvesterhci.io/v1.8/advanced/addons/kubeovn-operator) | 1.6 | Experimental | See section below |

## Advanced Networking (Kube-OVN)
In general, the initial implementation of Harvester's **core** Advanced Networking functionality provided by Kube-OVN is targeted to be GA in version 1.9.

The status of individual Advanced Networking functionality is tracked on this page:
https://github.com/harvester/harvester/wiki/Harvester-Advanced-Networking-%E2%80%90-KubeOVN-Feature-Maturity

## Disclaimer
Harvester is released under a "train" time-based model, not a feature-based release. This means if a feature or add-on is not ready to be promoted to GA it may slip to the next version with little warning. The above tracking guidance is there to provide information in a central place, but does not guarantee a release date.  To have the latest updates possible, please track the issue via the link in the table.

## Useful links
- Definition of Tech Preview and Experimental in Harvester Docs: https://docs.harvesterhci.io/v1.8/getting-started/document-conventions#feature-labels
- [ENHANCEMENT] Simplify add-on management #10648: https://github.com/harvester/harvester/issues/10648
- Tracking of experimental features in 1.9:
https://github.com/harvester/harvester/issues/10649