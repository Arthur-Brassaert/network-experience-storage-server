# Network Experience Phase 2 — JBOD storage server

**VIVES Network Experience · December 2026**

## My task

My assignment was to provide shared VM storage over NFS for a three-node Proxmox cluster, using TrueNAS and two DataON DNS-1600 JBODs. The goal was for either Dell PowerEdge R330 host to run the TrueNAS VM and take over storage if the other host failed. Vex, the third node, was a mini PC used for quorum.

## What I did

I set up TrueNAS as a Proxmox VM and passed the LSI SAS2308 controller through to it so the guest could access the physical disks in both shelves. I also fixed TrueNAS networking so its update check worked again.

| What I worked on | What I observed |
| --- | --- |
| Proxmox cluster and TrueNAS VM | I verified that the three-node cluster had quorum and that TrueNAS VM 100 detected the SAS2308 HBA. |
| Disk visibility | I tested the cabling with my teacher. Wither could see both shelves with Warden's shelf cables disconnected. Some SATA disks disappeared when both hosts were connected. |
| Drive qualification | Jamie labelled the bays. I matched the drives by serial number and compared SMART data. The follow-up report contained 29 freshly completed extended tests. |
| ZFS pool | I planned mirrors across both shelves. I verified that TrueNAS showed `enderchest` online with 11 two-disk mirrors, two available spares and no known data errors. The planned bay pairs are in the [pool layout](docs/storage/pool-layout-and-disk-selection.md). |
| Proxmox storage | I added the NFS share at Datacenter level and confirmed the storage was usable. A VM write and readback after restart and automatic host failover are still unrecorded. |

## Documentation

| Topic | What it covers |
| --- | --- |
| [Architecture](docs/architecture.md) | Node roles, connections and the known-good cabling |
| [Proxmox and HBA passthrough](docs/deployment/proxmox-and-hba.md) | TrueNAS VM, PCI mapping and verification |
| [TrueNAS and NFS](docs/deployment/truenas-and-nfs.md) | Network setup, export and Proxmox storage entry |
| [Disk inventory](docs/storage/disk-inventory.md) | Physical bays, models and capacities |
| [SMART test results](docs/storage/smart-test-results.md) | Test method, per-drive results and follow-up checks |
| [ZFS pool layout and disk selection](docs/storage/pool-layout-and-disk-selection.md) | Proposed mirrors, replacement drives and exclusions |

## Reused from the previous project

I reused parts of the PCI mapping, JBOD cabling and TrueNAS/NFS procedures from *Opdracht Switching & Routing*. I documented the changes in the current guides and kept the earlier storage guides in the [previous project archive](docs/previous-project/README.md).

The original SMART captures and full hardware identifiers are held in the local project evidence archive.
