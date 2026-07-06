
✅ GA | Fully supported and recommended for production use

🧪 Experimental | Available for evaluation and testing

🚧 Planned for future releases

❌   Not Supported 

⏳ Planned for next release (v1.10)
## Core Networking
Feature | v1.6 | v1.7 | v1.8 | v1.9 | ETA
-- | -- | -- | -- | -- | --
Overlay VM Networks | 🧪 | 🧪 | 🧪 | ✅ | ✅
Overlay Subnets | 🧪 | 🧪 | 🧪| ✅ | ✅
VPC | 🧪 | 🧪 | 🧪 | ✅ | ✅
VPC Peering | 🧪 | 🧪 | 🧪 | ✅ | ✅
DHCP | ❌ | ❌ | 🧪 | ✅ | ✅
Static IP Assignment | ❌   | ❌  | ❌  | 🧪 | ✅
VM-to-VM L2 Connectivity | 🧪 | 🧪 | 🧪 | ✅ | ✅
VM-to-VM L3 Connectivity | 🧪 | 🧪 | 🧪 | ✅ | ✅
Underlay Networking (Non VxLAN)| ❌ | ❌ | ❌ | 🧪 | ✅
Non-Mgmt Cluster Network as Underlay| ❌ | ❌ | ❌ | 🧪 | ✅
IPv6 / Dual Stack | ❌  | ❌  | ❌  | ❌  | ⏳

## External Connectivity
Feature | v1.6 | v1.7 | v1.8 | v1.9 | ETA
-- | -- | -- | -- | -- | --
Default VPC | 🧪 | 🧪 | 🧪 | ✅ | ✅
Custom VPC NAT GW | ❌ | ❌| ❌ | 🧪 | ✅
EIP | ❌ | ❌ | ❌ | 🧪 | ✅
SNAT | ❌ | ❌ | ❌| 🧪 | ✅
DNAT | ❌ | ❌ | ❌ | 🧪 | ✅
External Access from Overlay VMs | ❌ | ❌ | ❌ | 🧪 | ✅
Inbound Access to Overlay VMs | ❌ | ❌ | ❌ | 🧪 | ✅

## VM Integration
Feature | v1.6 | v1.7 | v1.8 | v1.9 | ETA
-- | -- | -- | -- | -- | --
VM Creation on Overlay Networks | 🧪 | 🧪 | 🧪 | ✅ | ✅
VM Creation on Underlay Networks | ❌ | ❌ | ❌ | 🧪 | ✅
Live Migration Support | ❌ | ❌ | ❌ | 🧪 | ✅

## Security and Network Isolation
Feature | v1.6 | v1.7 | v1.8 | v1.9 | ETA
-- | -- | -- | -- | -- | --
Private Subnets | 🧪 | 🧪 | 🧪 | ✅ | ✅
Tenant Isolation | 🧪 | 🧪 | 🧪 | ✅ | ✅
Network Policies | 🧪 | 🧪 | 🧪 | ✅ | ✅
Subnet ACLs      | 🧪 | 🧪 | 🧪 | ✅ | ✅
Underlay ACLs | ❌ | ❌ | ❌ | 🧪 | ✅
Micro-segmentation | 🧪 | 🧪 | 🧪 | ✅ | ✅

## Rancher Integration
Feature | v1.6 | v1.7 | v1.8 | v1.9 | ETA
-- | -- | -- | -- | -- | --
Guest clusters using Underlay Networks (default VPC) | ❌ | ❌ | ❌ | 🧪 | ✅
Guest clusters using Overlay Networks (custom VPC) | ❌ | ❌ | ❌ | 🧪 | ✅

## Advanced Features
Feature | v1.6 | v1.7 | v1.8 | v1.9 | ETA
-- | -- | -- | -- | -- | --
Load Balancer | ❌ | ❌ | ❌ | ❌ | ⏳
QoS Policies | ❌ | ❌ | ❌ | ❌ | ❌
Traffic Mirroring | ❌ | ❌ | ❌ | ❌ | ❌
Multi-Cluster Networking | ❌ | ❌ | ❌ | ❌ | ❌
BGP Integration (No NAT) | ❌ | ❌ | ❌ | ❌ | ⏳
VPC Egress Gateway | ❌ | ❌ | ❌ | ❌ | 🚧
Multicast Support  | ❌ | ❌ | ❌ | ❌ | ❌
