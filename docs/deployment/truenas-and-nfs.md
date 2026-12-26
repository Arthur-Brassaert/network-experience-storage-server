# TrueNAS and NFS

[Back to overview](../../README.md)

The dataset/export workflow was reused from the [previous TrueNAS/NFS guide](../previous-project/documentation/truenas-nfs.md). The old pool layout, addresses and account settings belong to that lab. This year's planned bay pairs and observed pool topology are listed in [pool layout and disk selection](../storage/pool-layout-and-disk-selection.md).

## TrueNAS networking and NFS

TrueNAS could reach the Proxmox hosts, but its update check failed. I configured the default gateway and DNS, then confirmed that the update check worked again.

The NFS export was intended for the host VLAN. I added the share under Datacenter storage in Proxmox for VM disks and confirmed on 26 December 2026 that the storage was usable. The final export settings and a VM write and readback after restart are still unrecorded.

## Set up the export and Proxmox storage

1. After verifying the intended pool, use a dedicated dataset for Proxmox VM storage. Record its full export path.
2. In TrueNAS, enable the dataset's NFS share and restrict it to the approved Proxmox hosts or host VLAN. Confirm that the chosen identity mapping and dataset permissions allow the intended access.
3. In Proxmox, use **Datacenter → Storage → Add → NFS**. Enter the TrueNAS address, select the export, enable **Disk image** for VM disks, and record the storage ID and the enabled nodes.
4. Keep VM 100's boot and EFI volumes accessible independently of this export. The TrueNAS VM must be able to start before it can serve NFS.
5. Use a disposable VM disk to verify a write and readback after restart.
