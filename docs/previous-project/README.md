# Opdracht Switching & Routing — storage archive

> Reused from last year's Switching & Routing project, May 2026. [Original file on GitHub](https://github.com/Jschacht06/opdracht-switching-routing/blob/280d6dd102c5f66abb5c1a0b92e9a6edef476c2c/README.md)
>
> This archive covers the previous lab's Proxmox nodes, TrueNAS VM, NFS storage, and JBOD cabling. Addresses are shown as placeholders. For this year's configuration, use the [Phase 2 overview](../../README.md).

## Infrastructure

| Host | Address | Role |
| --- | --- | --- |
| Zeus | `<previous-lab-address>:8006` | Proxmox node on a mini PC |
| Artemis | `<previous-lab-address>:8006` | Proxmox node that currently hosts the TrueNAS VM |
| Luc | `<previous-lab-address>:8006` | Proxmox node that was intended as the TrueNAS backup/failover node |
| TrueNAS | `<previous-lab-address>` | Storage manager |

## State of the previous lab

The original plan was to make the TrueNAS VM movable between Artemis and Luc. Artemis would normally run the VM, while Luc would be able to take over during maintenance or failure. Both nodes would have a PCI connection to the JBODs, and the TrueNAS VM disk would be replicated from Artemis to Luc.

That is not the current state of the rack.

The TrueNAS VM exists on Artemis and currently cannot be moved safely. Luc was taken out of the rack because of a hardware fault, so it is no longer available as a backup node for Artemis. Zeus is still present, but it is a mini PC and cannot connect to the JBOD hardware. Because of that, Zeus cannot replace Luc for the TrueNAS failover role.

The practical result is:

- Artemis is the only active node that can run the TrueNAS VM with the JBODs attached.
- There is currently no working backup/failover node for the Artemis TrueNAS setup.
- The intended Artemis-to-Luc VM failover design should be treated as documentation of the goal, not as the active production state.
- Any maintenance on Artemis or the JBOD path has to be planned carefully, because storage availability depends on that node.

## Intended Storage Design

The intended design was:

1. Artemis and Luc are both connected to the two JBODs.
2. Artemis runs the TrueNAS VM by default.
3. The JBODs are passed through to TrueNAS through the PCI adapters on both Artemis and Luc under the same name on datacenter level.
4. If Artemis goes down, Luc starts the same TrueNAS VM with its own PCI connection to the JBODs.
5. The VM disk is stored on `local-zfs` and replicated from Artemis to Luc every minute.

This design requires Luc to be physically present, healthy, and connected to the JBODs. Without Luc, the design is not operational.

## Documentation

| Topic | File |
| --- | --- |
| Proxmox setup | [documentation/proxmox.md](documentation/proxmox.md) |
| TrueNAS NFS setup | [documentation/truenas-nfs.md](documentation/truenas-nfs.md) |
| JBOD cabling | [documentation/jbod.md](documentation/jbod.md) |
