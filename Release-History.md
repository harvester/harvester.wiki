# Releases

* [Harvester v1.8.3](#harvester-v183) - Dec 2026
* [Harvester v1.9.1](#harvester-v191) - Nov 2026
* [Harvester v1.9.0](#harvester-v190) - Sep 2026
* [Harvester v1.8.2](#harvester-v182) - Aug 2026
* [Harvester v1.7.3](#harvester-v173) - Aug 2026
* [Harvester v1.7.2](#harvester-v172) - July 2026
* [Harvester v1.8.1](#harvester-v181) - June 2026
* [Harvester v1.8.0](#harvester-v180) - April 2026
* [Harvester v1.7.1](#harvester-v171) - February 2026
* [Harvester v1.7.0](#harvester-v170) - December 2025
* [Harvester v1.6.1](#harvester-v161) - October 2025
* [Harvester v1.6.0](#harvester-v160) - August 2025
* [Harvester v1.5.1](#harvester-v151) - June 2025
* [Harvester v1.4.3](#harvester-v143) - May 2025
* [Harvester v1.5.0](#harvester-v150) - April 2025
* [Harvester v1.4.2](#harvester-v142) - March 2025
* [Harvester v1.4.1](#harvester-v141) - January 2025
* [Harvester v1.4.0](#harvester-v140) - November 2024
* [Harvester v1.3.2](#harvester-v132) - September 2024
* [Harvester v1.3.1](#harvester-v131) - June 2024
* [Harvester v1.2.2](#harvester-v122) - May 2024
* [Harvester v1.3.0](#harvester-v130) - March 2024
* [Harvester v1.1.3](#harvester-v113) - December 2023
* [Harvester v1.2.1](#harvester-v121) - October 2023
* [Harvester v1.2.0](#harvester-v120) - September 2023
* [Harvester v1.1.2](#harvester-v112) - April 2023
* [Harvester v1.1.1](#harvester-v111) - December 2022
* [Harvester v1.1.0](#harvester-v110) - October 2022
* [Harvester v1.0.3](#harvester-v103) - August 2022
* [Harvester v1.0.2](#harvester-v102) - May 2022
* [Harvester v1.0.1](#harvester-v101) - April 2022
* [Harvester v1.0.0](#harvester-v100) - December 2021
* [Harvester v0.3.0](#harvester-v100) - October 2021
* [Harvester v0.2.0](#harvester-v100) - April 2021

## Harvester v1.8.3
* [Release Notes](https://github.com/harvester/harvester/releases/tag/v1.8.3)
> [!Important]
> 1.8.3 is a patch version and a security patch release. See the release notes for details of all issues patched.
* Dependent Component Upgrade
  * K8s - RKE2 v1.35
  * Longhorn - v1.11
  * Rancher - v2.14
  * KubeVirt - v1.7.4
  * Kube-OVN - v1.15
  * SLE Micro - v6.2
  * CDI - 1.64.0


## Harvester v1.9.1
* [Release Notes](https://github.com/harvester/harvester/releases/tag/v1.9.1)
* Dependent Component Upgrade
  * K8s - RKE2 v1.36
  * Longhorn - v1.12
  * Rancher - v2.15
  * KubeVirt - v1.8
  * Kube-OVN - v1.16
  * SLE Micro - v6.2
  * CDI - 1.65
* [Harvester MCP server for Rancher Liz integration](https://github.com/harvester/harvester/issues/10373)
* [Graduate bare-metal container workload support to GA](https://github.com/harvester/harvester/issues/5820)
* [LVM CSI driver - GA](https://github.com/harvester/harvester/issues/10564)
* [Virtual Machine Auto Balance (descheduler) GA](https://github.com/harvester/harvester/issues/10779)

## Harvester v1.9.0
* [Release Notes](https://github.com/harvester/harvester/releases/tag/v1.9.0)
* Dependent Component Upgrade
  * K8s - RKE2 v1.36
  * Longhorn - v1.12
  * Rancher - v2.15
  * KubeVirt - v1.8
  * Kube-OVN - v1.16
  * SLE Micro - v6.2
  * CDI - 1.65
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

## Harvester v1.8.2
* [Release Notes](https://github.com/harvester/harvester/releases/tag/v1.8.2)
> [!Important]
> 1.8.2 is a patch version and a security patch release. See the release notes for details of all issues patched.
* Dependent Component Upgrade
  * K8s - RKE2 v1.35
  * Longhorn - v1.11
  * Rancher - v2.14
  * KubeVirt - v1.7.4
  * Kube-OVN - v1.15
  * SLE Micro - v6.2
  * CDI - 1.64.0

## Harvester v1.7.3
* [Release Notes](https://github.com/harvester/harvester/releases/tag/v1.7.3)
> [!Important]
> 1.7.3 is a patch version and a security patch release. See the release notes for details of all issues patched.
* Dependent Component Upgrade
  * K8s - RKE2 v1.34
  * Longhorn - v1.10
  * Rancher - v2.13
  * KubeVirt - v1.6
  * Kube-OVN - v1.14
  * SLE Micro - v6.1
  * CDI - 1.64.0


## Harvester v1.7.2
* [Release Notes](https://github.com/harvester/harvester/releases/tag/v1.7.2)
> [!Important]
> 1.7.2 is a patch version and a security patch release. See the release notes for details of all issues patched.
* Dependent Component Upgrade
  * RKE2 - v1.34.9+rke2r1
  * Longhorn - v1.10.2
  * Rancher - v2.13.3
  * KubeVirt - v1.6.6
  * Kube-OVN - v1.14.10
  * SLE Micro - v6.1
  * CDI - 1.64.0

## Harvester v1.8.1
* [Release Notes](https://github.com/harvester/harvester/releases/tag/v1.8.1)
* Dependent Component Upgrade
  * K8s - RKE2 v1.35.6
  * Longhorn - v1.11.2
  * Rancher - v2.14.2
  * KubeVirt - v1.7.0
  * Kube-OVN - v1.15.4
  * SLE Micro - v6.2
  * CDI - 1.64.0

## Harvester v1.8.0
* [Release Notes](https://github.com/harvester/harvester/releases/tag/v1.8.0)
* Dependent Component Upgrade
  * K8s - RKE2 v1.35.2
  * Longhorn - v1.11.1
  * Rancher - v2.14.0
  * KubeVirt - v1.7.0
  * Kube-OVN - v1.15.4
  * SLE Micro - v6.2
  * CDI - 1.62.0
* [New Upgrade Manager](https://github.com/harvester/harvester/issues/7112) - _**Experimental**_
* [Bump base OS to SL Micro 6.2](https://github.com/harvester/harvester/issues/9342)
* [Storage Migration to live migrate VMs to different storage provider](https://github.com/harvester/harvester/issues/8285)
* [Reduce Longhorn resource reservations when using 3rd party storage](https://github.com/harvester/harvester/issues/7867)
* [Hotplug for CD-ROM](https://github.com/harvester/harvester/issues/8283)
* [Pod Security Admission (PSA) Integration](https://github.com/harvester/harvester/issues/8196)
* [Backup and restore through harvester-csi-driver in guest cluster](https://github.com/harvester/harvester/issues/2661)
* [Notify User List of VMs Pending Restart](https://github.com/harvester/harvester/issues/8411)
* [CPU Masking for VM Live Migration](https://github.com/harvester/harvester/issues/3015)
* [UI for VPC network topology](https://github.com/harvester/harvester/issues/9748)
* [Add more Harvester RBAC roles in Rancher](https://github.com/harvester/harvester/issues/7909)
* [Support Layer 3 connectivity on user defined cluster network to act as underlay](https://github.com/harvester/harvester/issues/7834)
* [Improve the non-wwn device operations](https://github.com/harvester/harvester/issues/6261)
* [SUSE Observability Stack Pack](https://github.com/harvester/harvester/issues/8282)

## Harvester v1.7.1
* [Release Notes](https://github.com/harvester/harvester/releases/tag/v1.7.1)
* Dependent Component Upgrade
  * CDI - 1.62.0
  * K8s - RKE2 v1.34
  * Longhorn - v1.10.2
  * Rancher - v2.13.1
  * KubeVirt - v1.6.3
  * Kube-OVN - 1.14.10
  * SL Micro - v6.1

## Harvester v1.7.0
* [Release Notes](https://github.com/harvester/harvester/releases/tag/v1.7.0)
* Dependent Component Upgrade
  * CDI - 1.62.0
  * K8s - RKE2 v1.34
  * Longhorn - v1.10.1
  * Rancher - v2.13.0
  * KubeVirt - v1.6.3
  * Kube-OVN - 1.14.10
  * SL Micro - v6.1
* Highlights moved from the [Roadmap Page](https://github.com/harvester/harvester/wiki/Roadmap) on release (see the [release notes](https://github.com/harvester/harvester/releases/tag/v1.7.0) for full list of Features, Enhancements, and Bug Fixes)
  * [Containerized Upgrade Repo](https://github.com/harvester/harvester/issues/7101)
  * [Automatic VM Workload Rebalancing](https://github.com/harvester/harvester/issues/2311)
  * [Nvidia MIG-based vGPUs](https://github.com/harvester/harvester/issues/8652)
  * [SLE Micro 6 Base OS](https://github.com/harvester/harvester/issues/7025)
  * [Hotplug Resource – NIC](https://github.com/harvester/harvester/issues/7042)
  * [Pause-Ability of Node Upgrades](https://github.com/harvester/harvester/issues/8980)
  * [Shared VM Disk for Third Party Storage](https://github.com/harvester/harvester/issues/8422)
  * [Transparent Hugepage Support](https://github.com/harvester/harvester/issues/5006)
  * [VM VLAN Trunking](https://github.com/harvester/harvester/issues/766)
  * [VM Importer – OVF Import](https://github.com/harvester/harvester/issues/4742)
  * [Support Volume Snapshots in Guest Clusters](https://github.com/harvester/harvester/issues/3778)
  * [Multipath Device Support for node-disk-manager](https://github.com/harvester/harvester/issues/6975)

## Harvester v1.6.1
* [Release Notes](https://github.com/harvester/harvester/releases/tag/v1.6.1)
* Dependent Component Upgrade
  * K8s - RKE2 v1.33
  * Longhorn - v1.9.2
  * Rancher - v2.12.2
  * KubeVirt - v1.5.2
  * SLE Micro - v5.5

## Harvester v1.6.0
* Dependent Component Upgrade
  * K8s - RKE2 v1.33
  * Longhorn - v1.9.1
  * Rancher - v2.12.0
  * KubeVirt - v1.5.2
  * Kube-OVN - 1.13.13
  * SLE Micro - v5.5
* [Kube-OVN integration for SDN](https://github.com/harvester/harvester/issues/7397) - _**Experimental**_ 
  * [Kube-OVN install operator](https://github.com/harvester/harvester/issues/7936)
  * [Virtual Switch/Router](https://github.com/harvester/harvester/issues/7332)
  * [Network microsegmentation via network policy](https://github.com/harvester/harvester/issues/7381)
  * [VXLAN support](https://github.com/harvester/harvester/issues/2322)
* [3rd-party storage enhancements](https://github.com/harvester/harvester/issues/8026)
  * [Extend vm-import-controller to support 3rd party CSI](https://github.com/harvester/harvester/issues/8074)
  * [3rd party CSI support for guest clusters provisioned by rancher](https://github.com/harvester/harvester/issues/8075)
  * [Harvester CSI changes for supporting 3rd party CSI volumes for guest workloads](https://github.com/harvester/harvester/issues/8076)
  * [Expose CDI settings in Harvester to allow fine-tuning CDI settings for day 2 operations](https://github.com/harvester/harvester/issues/8077)
  * [Online resize of disks/volumes attached to virtual machines](https://github.com/harvester/harvester/issues/2811)
* [Airgap Upgrade via ISO upload](https://github.com/harvester/harvester/issues/8078)
* [Live migration network](https://github.com/harvester/harvester/issues/5848)
* [Live migration progress awareness](https://github.com/harvester/harvester/issues/4352)
* [Longhorn v1 data engine - volume encryption GA](https://github.com/harvester/harvester/issues/8148)
* [CPU / Memory hotplug support](https://github.com/harvester/harvester/issues/5835)

## Harvester v1.5.1
* Dependent Component Upgrade
  * K8s - v1.32.4
  * Longhorn - v1.8.2
  * Rancher - v2.11.2 (embedded & external)
  * KubeVirt - v1.4.0
  * SLE Micro - v5.5

## Harvester v1.4.3
* Dependent Component Upgrade
  * K8s - v1.31.7+rke2r1
  * Longhorn - v1.7.3
  * Rancher - v2.10.3
  * KubeVirt - v1.3.1
  * SLE Micro - v5.5

## Harvester v1.5.0

* Dependent Component Upgrade
  * K8s - v1.32.3
  * Longhorn - v1.8.1
  * Rancher - v2.11.0 (embedded & external)
  * KubeVirt - v1.4.0
  * SLE Micro - v5.5
* Third-party Storage Enablement
  * [Third-party Storage for VM Boot Disk](https://github.com/harvester/harvester/issues/1199)
  * [NFS/shared storage for virtual machines ](https://github.com/harvester/harvester/issues/2272)
  * [Longhorn v2 data engine - boot volume and backing image support](https://github.com/harvester/harvester/issues/7521)
  * [Longhorn v2 data engine - live migration ](https://github.com/harvester/harvester/issues/7522)
* ARM Support

## Harvester v1.4.2

* Dependent Component Upgrade
  * K8s - v1.31.4+rke2r1
  * Longhorn - v1.7.2
  * Rancher - v2.10.1
  * KubeVirt - v1.3.1
  * SLE Micro - v5.5

## Harvester v1.4.1

* Dependent Component Upgrade
  * K8s - v1.30
    *  If v1.4.0 is considered stable, proceed with this update; otherwise, remain on version v1.29.)
  * Longhorn - v1.7.2
  * Rancher - v2.9.3
  * KubeVirt - v1.2.2
  * SLE Micro - v5.5

## Harvester v1.4.0

* Dependent Component Upgrade
  * K8s - v1.29
  * Longhorn - v1.7.1
  * Rancher - v2.9.1
  * KubeVirt - v1.2.2
  * SLE Micro - v5.5
* [Local volume Support w/o Live Migration](https://github.com/harvester/harvester/issues/5724) (Experimental)
* [RWX volume for Guest Cluster Workload](https://github.com/harvester/harvester/issues/1992)
* [Restore VMs into a new Harvester cluster](https://github.com/harvester/harvester/issues/2237)
* [Scheduling of VM Backups](https://github.com/harvester/harvester/issues/2756)
* [CPU Pinning](https://github.com/harvester/harvester/issues/2305)
* [USB Passthrough​](https://github.com/harvester/harvester/issues/1710)
* [Improving Maintenance Mode](https://github.com/harvester/harvester/issues/5069)
* [VM Snapshot Space Management](https://github.com/harvester/harvester/issues/4478)
* [Longhorn v2 Data Engine support](https://github.com/harvester/harvester/issues/5274) (Experimental)
* [Volume Encryption](https://github.com/harvester/harvester/issues/3129) (Experimental)
* [Third-Party Storage for Diskless Servers](https://github.com/harvester/harvester/issues/5150)

## Harvester v1.3.2

* Dependent Component Upgrade
  * K8s - v1.28
  * Longhorn - v1.6.2
  * Rancher - v2.8.4
  * KubeVirt - v1.1.1
  * SLE Micro - v5.4
* Stabilization
* Security patches

## Harvester v1.3.1

* Dependent Component Upgrade
  * K8s v1.27
  * Longhorn v1.6.2
  * Rancher v2.8.3
  * KubeVirt v1.1.1
* Stabilization
* Security patches

## Harvester v1.2.2

* Dependent Component Upgrade
  * K8s v1.26
  * Longhorn v1.5.5
  * Rancher v2.8.2
  * KubeVirt v1.1.1
* Stabilization
* Security patches

## Harvester v1.3.0

* [vGPU support](https://github.com/harvester/harvester/issues/2764)
* [Optimize for Frequent Power-off/Power-On operating procedures](https://github.com/harvester/harvester/issues/3261)
* [Two nodes (with witness) support​](https://github.com/harvester/harvester/issues/3266)
* Manage DHCP
* ARM Support (Technical preview)
* Fleet management for Harvester (Technical preview)

## Harvester v1.1.3

N/A

## Harvester v1.2.1

N/A

## Harvester v1.2.0

* [Harvester extension](https://github.com/harvester/harvester/issues/2769)
* [Out of box Rancher experience(Experimental)](https://github.com/harvester/harvester/issues/2679)
* [Reduced resource footprint](https://github.com/harvester/harvester/issues/3262)
* [Third-party storage support for non-root disk](https://github.com/harvester/harvester/issues/2405)
* [SRIOV VF passthrough support](https://github.com/harvester/harvester/issues/2763)
* [Enhanced Cloud Provider support](https://github.com/harvester/harvester/issues/2134)
* [Support configure Harvester cluster after installation](https://github.com/harvester/harvester/issues/2198)
* [Hardware error detection](https://github.com/harvester/harvester/issues/2318)

## Harvester v1.1.2

* Create a template from VM that includes the root and data disks [[#3545](https://github.com/harvester/harvester/issues/3545)]
* Maintenance mode doesn't drain the node [[#3363](https://github.com/harvester/harvester/issues/3363)]
* Harvester node driver supports multiple NICs and multiple disks [[#3359](https://github.com/harvester/harvester/issues/3359)]
* Harvester CSI Driver supports storage tiering [[#3052](https://github.com/harvester/harvester/issues/3052)]
* terraform-provider-rancher2 to support to add additional NIC and disks [[#2733](https://github.com/harvester/harvester/issues/2733)]

## Harvester v1.1.1

* Stabilization

## Harvester v1.1.0

* [Log collection and export](https://github.com/rancher/harvester/issues/577) and [Event recording](https://github.com/rancher/harvester/issues/578)
  *   Syslog forwarding of hypervisor host logs
* [PCI-E passthrough (and GPU support)](https://github.com/harvester/harvester/issues/992)
* VM Snapshot enhancement
  * [VM Snapshot/revert](https://github.com/rancher/harvester/issues/553)
  * [VM clone based on in-cluster snapshot](https://github.com/rancher/harvester/issues/569)
* [Storage Network](https://github.com/harvester/harvester/issues/1055)
* [Enhanced image management](https://github.com/harvester/harvester/issues/2319)
* [VLAN for mgmt network](https://github.com/harvester/harvester/issues/2236)
* [Support seamless migration from other virtualization platforms.](https://github.com/harvester/harvester/issues/2274)

## Harvester v1.0.3

* [Rebase Harvester on SLE Micro for Rancher](https://github.com/harvester/harvester/issues/1933)

## Harvester v1.0.2

* [Upgrade from v1.0.1](https://github.com/harvester/harvester/issues/1861)
* [Support bundle for a single node](https://github.com/harvester/harvester/issues/1864)
* [Legacy Iso for older servers](https://github.com/harvester/harvester/issues/2023)
* [Enhancement of qemu-guest-agent design](https://github.com/harvester/harvester/issues/2002)
* [WebUI adds setting of monitoring-prometheus-node-exporter](https://github.com/harvester/harvester/issues/2075)
* [Harvester NODE IP, VIP enhancement](https://github.com/harvester/harvester/issues/1683)

## Harvester v1.0.1

* [Upgrade from v1.0.0](https://docs.harvesterhci.io/v1.0/upgrade/automatic/)
* [Harvester RKE2 node driver enhancement](https://github.com/harvester/harvester/issues?q=is%3Aissue+label%3Aarea%2Fnode-driver+milestone%3Av1.0.1+)
* [VM soft reboot/shutdown](https://github.com/harvester/harvester/issues/574)
* [Allow using additional data disks during installation](https://github.com/harvester/harvester/issues/1728)
* [Windows Server (2019 & 2022) Support Enhancement](https://github.com/harvester/harvester/issues?q=is%3Aissue+windows+label%3Aarea%2Fwindows+milestone%3Av1.0.1+)
* [Load Balancer Enhancement of the Harvester node driver cluster](https://github.com/harvester/harvester/issues?q=is%3Aissue+label%3Aarea%2Fload-balancer+milestone%3Av1.0.1+)

## Harvester v1.0.0

*   Stabilization

## Harvester v0.2.0

*   [VM Live Migration](https://github.com/rancher/harvester/issues/384)
*   [VM backup/restore](https://github.com/harvester/harvester/issues/385)
*   [Backing image support to shorten the VM starting time](https://github.com/rancher/harvester/issues/227)
*   [PXE support](https://github.com/rancher/harvester/issues/217) 
    *   iPXE on Packet
*   [Zero downtime upgrade](https://github.com/rancher/harvester/issues/383)
    *   **NOTE: Due to pending OS changes in the future, the upgrade might be unsupported until GA release.**
*   [Per node NIC configuration](https://github.com/harvester/harvester/issues/369)
*   [Install Rancher with Harvester](https://github.com/rancher/harvester/issues/513)
*   [Provision Kubernetes cluster using Harvester and Rancher](https://github.com/rancher/harvester/issues/512)  
*   [Support bundle](https://github.com/rancher/harvester/issues/579)

## Harvester v0.3.0

*   [End-to-end test framework](https://github.com/rancher/harvester/issues/551)
*   [Harvester/Rancher UI interaction improvement](https://github.com/harvester/harvester/issues/755)
    *   Central view into VM data within Rancher's VUE UI or some other UI equivalent
*   [Harvester as Kubernetes Cloud Provider](https://github.com/rancher/harvester/issues/633)
    *   Including [Built-in HA load balancer](https://github.com/rancher/harvester/issues/632)
*   [Harvester as Terraform Provider](https://github.com/rancher/harvester/issues/634)
*   [Hot-plug disk support](https://github.com/rancher/harvester/issues/283)
    *   Including live migration
*   [Guest Kubernetes cluster CSI driver](https://github.com/rancher/harvester/issues/580)
    *   Provide bare metal storage via Longhorn to the VM Kubernetes clusters inside the Harvester.
*   [Multi-tenant](https://github.com/rancher/harvester/issues/582)
    *   [Including Rancher authentication integration](https://github.com/rancher/harvester/issues/552)
*   [Node eviction](https://github.com/rancher/harvester/issues/573)
*   [Replace K3OS](https://github.com/rancher/harvester/issues/581)
*   [Monitoring dashboard and endpoint for Prometheus](https://github.com/rancher/harvester/issues/576)
    *   Including real-time storage performance metrics 
*   [Template from VM including root and data disk](https://github.com/rancher/harvester/issues/571)
*   [Image upload](https://github.com/rancher/harvester/issues/570)
*   [Create image from volume](https://github.com/rancher/harvester/issues/568)
*   [Multidisk management](https://github.com/harvester/harvester/issues/747)