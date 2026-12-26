# Network Experience Phase 2 — JBOD storage server

**VIVES Network Experience · December 2026**

We built a storage lab around two Dell PowerEdge R330 hosts, a mini PC for quorum and two DataON DNS-1600 disk shelves. TrueNAS runs as a VM in Proxmox and sees the shelf disks through an LSI SAS2308 controller passed through to the guest. The design goal was for either Dell host to take over storage.

My work included setting up the TrueNAS VM, troubleshooting PCI passthrough and shelf cabling with the teacher, matching and testing the drives, planning the ZFS mirrors, fixing TrueNAS networking and adding the NFS share at Datacenter level in Proxmox.

| What we worked on | Result |
| --- | --- |
| Proxmox cluster and TrueNAS VM | Three-node quorum was observed. TrueNAS VM 100 started and detected the SAS2308 HBA. |
| Disk visibility | Wither could see both shelves with Warden's shelf cables disconnected. The dual-host test gave incomplete SATA visibility. |
| Drive qualification | Jamie labelled the bays. I matched the drives by serial number and compared SMART data. The follow-up report contained 29 freshly completed extended tests. |
| ZFS pool | TrueNAS showed `enderchest` online with 11 two-disk mirrors, two available spares and no known data errors. The planned bay pairs are in the [pool layout](docs/storage/pool-layout-and-disk-selection.md). |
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

The earlier *Opdracht Switching & Routing* project is the source for parts of the PCI mapping, JBOD cabling and TrueNAS/NFS procedures. The current guides identify what was reused and what changed for this setup. The [previous project archive](docs/previous-project/README.md) contains its README and all ten documentation files, including the Docker and application guides from that assignment.

The original SMART captures and full hardware identifiers are held in the local project evidence archive.
