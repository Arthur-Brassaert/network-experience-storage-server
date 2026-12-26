# Architecture

[Back to overview](../README.md)

## Lab layout

| Component | Role in the lab |
| --- | --- |
| Wither | Dell PowerEdge R330. Ran TrueNAS with both JBODs in the working single-host configuration. |
| Warden | Second PowerEdge R330. Used for controller and cabling tests. The intended standby host. |
| Vex | Mini PC and third Proxmox cluster member for quorum. |
| TrueNAS SCALE | VM 100, with four vCPUs, 12 GiB RAM and a 32 GiB virtual boot disk in the recorded configuration. The VM uses the passed-through HBA for the shelf drives. |
| JBOD A and B | Two DataON DNS-1600 shelves with a mix of SAS and SATA drives. The bays are labelled A and B in the [inventory](storage/disk-inventory.md). |

The Proxmox cluster is named `enderchest`. The December cluster check showed three votes, a quorum requirement of two and an active quorum over `knet`.

## Shelf cabling

When both servers were cabled to the shelves, drive visibility changed with the host and cabling. With my teacher, I traced the missing disks to the SATA paths in this mixed SAS/SATA setup. The SATA disks were accessible through one controller at a time in the tested configuration.

After disconnecting Warden's shelf cables and running VM 100 on Wither, I saw both shelves and reported 39 drive entries, including one disk that returned 0 B. I checked the shelf labels, reseated a drive and matched serial numbers to the physical bays. The later bay scan counted 37 installed drives in a separate capture, after the unusable 0 B drive was removed from the inventory. See the [inventory and health results](storage/disk-inventory.md) for the later capture.

The [previous JBOD cabling guide](previous-project/documentation/jbod.md) informed the physical setup. Its dual-host layout was a design reference. In this lab, the working state had both shelves attached to Wither only. Standby takeover remains unverified.
