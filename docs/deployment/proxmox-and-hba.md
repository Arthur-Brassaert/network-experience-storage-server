# Proxmox and HBA passthrough

[Back to overview](../../README.md)

The PCI resource-mapping procedure was reused from the [previous Proxmox guide](../previous-project/documentation/proxmox.md). For Phase 2, the controller is the LSI SAS2308. Each host's PCI address and IOMMU group need to be checked on that host.

## PCI passthrough

I set up the TrueNAS VM and used a VirtIO graphics device to fix the unreadable console. I mapped the LSI SAS2308 controller so the guest could access and identify the physical shelf drives. This also let me run SMART tests on the drives from TrueNAS.

The first passthrough attempts could make a host unresponsive. I compared the PCI devices and IOMMU groups on both hosts. On Wither, I recorded the SAS2308 isolated in its IOMMU group with ACS enabled in the setup. The Proxmox host bound the controller to `vfio-pci`, and the TrueNAS guest detected it with `mpt3sas`. The VM started and the host's `rpool` reported ONLINE. I also investigated a separate PERC H330 boot warning while troubleshooting Warden.

## Repeat the setup checks

1. On the active host, identify the shelf HBA with `lspci -nnk` and check its IOMMU group. Wither reported it at `02:00.0` in the recorded capture. Verify the address before using it.
2. In Proxmox, check the Datacenter PCI resource mapping and the mapped device attached to VM 100. A standby host needs its own entry under the same mapping name for a planned move.
3. Start the guest on the host with verified shelf connectivity. Confirm the guest detects the SAS2308 and compare its disk list with the [physical bay inventory](../storage/disk-inventory.md). Verify the host still has access to its own boot storage.
4. Record the VM configuration and disk visibility before attempting a move. A cold move of this passthrough VM requires a stop and restart. Confirm that the target host can see all the selected drives before a standby move.
