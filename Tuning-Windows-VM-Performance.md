
Harvester uses KubeVirt as the virtualization layer to manage virtual machines on Kubernetes. For instructions on creating and running Windows VMs on SUSE Virtualization, refer to the document [Running Windows VMs on SUSE Virtualization](https://docs.harvesterhci.io/v1.8/vm/create-windows-vm). After creating a Windows VM, apply the tuning recommendations described in this document to optimize performance.

> _This article will focus on the compute and storage tuning for the Windows VM._

## Factors that affect Windows VM performance

There are several factors that can affect the performance of a Windows VM on SUSE Virtualization. Some of the most common ones include the choice of **disk drivers**, the **CPU model**, **Hyper-V enlightenments** and **IOThreads**. By tuning these parameters, you can significantly improve the performance of your Windows VM.

### DISK Drivers

The most common disk driver for Windows VM is either VirtIO or VirtIO SCSI. The VirtIO driver is a paravirtualized driver that provides better performance. The VirtIO SCSI driver is used for the hotplug device. It can also perform well after tuning.

Here is the corresponding spec snippet for the disk device in the VM spec:
```
// For SCSI driver
  devices:
    - disk:
        bus: scsi
      name: vol001
```

```
// For VirtIO driver
  devices:
    - disk:
        bus: virtio
      name: vol001
```

We can see results for both drivers in the following table:

#### Performance

| Test Item | SCSI | VirtIO |
|---|---|---|
| Seq Write 128K | 551.5 MB/s | 544.0 MB/s |
| Seq Read 128K | 1,397.6 MB/s | 1,422.1 MB/s |
| Rand Write 4K | 28,240 IOPS | 45,226 IOPS |
| Rand Read 4K | 31,093 IOPS | 36,296 IOPS |
| Rand Mix 4K (60R/40W) |  29,479 IOPS | 37,672 IOPS |

#### Latency

| Test Item | SCSI | VirtIO |
|---|---|---|
| Seq Write 128K | 232.06 ms | 235.28 ms |
| Seq Read 128K | 91.55 ms | 90.00 ms |
| Rand Write 4K | 31.46 ms | 22.61 ms |
| Rand Read 4K | 30.55 ms | 28.19 ms |
| Rand Mix 4K (60R/40W) | 31.16 ms | 27.16 ms |


### CPU Model

For the CPU model, we recommend the host-passthrough mode for optimal performance. This mode allows the VM to see the same CPU features as the host, which can improve performance for certain workloads.

### Hyper-V enlightenments

Hyper-V enlightenments are a set of features that allow Windows to run more efficiently on a hypervisor. Enabling these features can improve performance by allowing Windows to better utilize the underlying hardware. KubeVirt also supports a set of Hyper-V enlightenments that can be enabled in the VM spec. Check the [official document](https://kubevirt.io/user-guide/user_workloads/guest_operating_system_information/#hyperv-optimizations) for more details.

Here is an example spec snippet for enabling Hyper-V enlightenments in the VM spec:
```
  domain:
    clock:
      timer:
        hyperv: {}
    features:
      hyperv:
        ipi: {}
        relaxed: {}
        reset: {}
        runtime: {}
        spinlocks:
          spinlocks: 8191
        synic: {}
        synictimer: {}
        vapic: {}
        vpindex: {}
```

You can use "edit yaml" in the UI to edit the VM spec and add the above snippet to enable Hyper-V enlightenments. See the screenshot below for the UI operation:

<img width="1618" height="67" alt="hyperv_clocks" src="https://github.com/user-attachments/assets/0b0939d0-731d-4675-8679-f18f6ed501df" />
<img width="1616" height="228" alt="hyperv_features" src="https://github.com/user-attachments/assets/65d6067e-fdaf-46e0-a5e3-33e45db44815" />

#### Performance
| Test Item | SCSI | SCSI + Hyper-V enlightenments | VirtIO | VirtIO + Hyper-V enlightenments |
|---|---|---|---|---|
| Seq Write 128K | 551.5 MB/s | 564.4 MB/s | 544.0 MB/s | 557.2 MB/s |
| Seq Read 128K | 1,397.6 MB/s | 1,430.8 MB/s | 1,422.1 MB/s | 1,419.3 MB/s |
| Rand Write 4K | 28,240 IOPS | 43,618 IOPS | 45,226 IOPS | 44,206 IOPS |
| Rand Read 4K | 31,093 IOPS | 36,694 IOPS | 36,296 IOPS | 36,627 IOPS |
| Rand Mix 4K (60R/40W) | 29,479 IOPS | 38,231 IOPS | 37,672 IOPS | 37,996 IOPS |

#### Latency
| Test Item | SCSI | SCSI + Hyper-V enlightenments | VirtIO | VirtIO + Hyper-V enlightenments |
|---|---|---|---|---|
| Seq Write 128K | 232.06 ms | 226.78 ms | 235.28 ms | 229.70 ms |
| Seq Read 128K | 91.55 ms | 89.45 ms | 90.00 ms | 90.18 ms |
| Rand Write 4K | 31.46 ms | 23.47 ms | 22.61 ms | 23.16 ms |
| Rand Read 4K | 30.55 ms | 27.90 ms | 28.19 ms | 27.95 ms |
| Rand Mix 4K (60R/40W) | 31.16 ms | 26.78 ms | 27.16 ms | 26.95 ms |


### IOThreads and MultiQueue

> _You can only use IOThreads with VirtIO. The SCSI device would be done with a SCSI controller, but currently, Kubevirt doesn't support IOThreads for the SCSI controller._

IOThreads can improve performance for I/O intensive workloads by dedicating a thread to handle I/O operations. Kubevirt supports various IOThread Policies. Check the [official document](https://kubevirt.io/user-guide/storage/disks_and_volumes/#high-performance-features) for more details.

In this article, we recommend using the supplementalPool policy and enabling [Block Multi-Queue](https://kubevirt.io/user-guide/storage/disks_and_volumes/#virtio-block-multi-queue) for better performance.

Here is an example spec snippet for enabling IOThreads and MultiQueue in the VM spec:
```
spec:
  domain:
    ioThreadsPolicy: supplementalPool
    ioThreads:
      SupplementalPoolThreadCount: 4
  devices:
    - disk:
        bus: virtio
        multiQueue: true
      name: vol001
```

#### Performance
| Test Item | VirtIO + Hyper-V enlightenments | VirtIO + Hyper-V enlightenments + SupplementalPool |
|---|---|---|
| Seq Write 128K | 557.2 MB/s | 563.2 MB/s |
| Seq Read 128K | 1,419.3 MB/s | 1,428.7 MB/s |
| Rand Write 4K | 44,206 IOPS | 43,397 IOPS |
| Rand Read 4K | 36,627 IOPS | 37,006 IOPS |
| Rand Mix 4K (60R/40W) | 37,996 IOPS | 38,236 IOPS |

#### Latency
| Test Item | VirtIO + Hyper-V enlightenments | VirtIO + Hyper-V enlightenments + SupplementalPool |
|---|---|---|
| Seq Write 128K | 229.70 ms | 227.28 ms |
| Seq Read 128K | 90.18 ms | 89.59 ms |
| Rand Write 4K | 23.16 ms | 23.59 ms |
| Rand Read 4K | 27.95 ms | 27.67 ms |
| Rand Mix 4K (60R/40W) | 26.95 ms | 26.78 ms |

Why didn't we see a significant performance improvement after enabling IOThreads and MultiQueue? Because this test scenario has only one disk and no other disks to contend for the IOThread, the performance improvement is not significant. For scenarios with multiple disks, the performance improvement should be more noticeable.

### Summary of the performance result:

<img width="983" height="388" alt="Seq_mbs" src="https://github.com/user-attachments/assets/8ea732b6-c200-4ec6-957d-253a06447066" />
<img width="977" height="384" alt="Rand_iops" src="https://github.com/user-attachments/assets/6b47f484-80f9-4238-bb79-e37bfbd8b837" />
<img width="977" height="380" alt="Avg_latency" src="https://github.com/user-attachments/assets/6684ccd6-6266-4343-b6a2-1b4fde7766d8" />

## Conclusion
The results show that choosing the right disk driver, enabling Hyper-V enlightenments, and using IOThreads can significantly improve the performance of a Windows VM on SUSE Virtualization. VirtIO and VirtIO SCSI give similar results once tuned. For multiple disks, VirtIO works better because it supports IOThreads and MultiQueue, offering higher performance. We recommend using VirtIO as the disk driver for Windows VMs on SUSE Virtualization and enabling Hyper-V enlightenments and IOThreads for best performance.


So, the following two combinations would be the best practice for the Windows VM performance tuning on SUSE Virtualization:
- VirtIO SCSI + Hyper-V enlightenments
- VirtIO + Hyper-V enlightenments + IOThreads


## Appendix: Test Environment and Tool

- Benchmark Tools: DISKSPD v2.2 (https://github.com/microsoft/diskspd/releases/tag/v2.2)
- Windows Version: Windows Server 2022
- SUSE Virtualization Version: SUSE Virtualization 1.8.0
- Kubevirt Version: Kubevirt 1.7.0
- Longhorn Version: Longhorn v1.11.1
- CPU: INTEL(R) XEON(R) SILVER 4509Y
- SSD: VK000960KYDPT 960GB NVMe SSD
