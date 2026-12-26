# ZFS pool layout and disk selection

[Back to overview](../../README.md)

## Observed pool topology

On 26 December 2026, `zpool status -v` showed **`enderchest` ONLINE** with 11 two-disk mirrors, all 22 member devices online and two spare devices marked `AVAIL`. The output reported zero read, write and checksum errors and no known data errors.

## Planned physical bay pairs

I planned one pool with **11 two-disk mirror vdevs**. Each pair spans the two shelves. A single-shelf outage leaves one member of each mirror, provided the surviving shelf and host paths remain accessible. The design uses seven 1 TB SATA pairs and four 600 GB SAS pairs, for **about 9.40 TB (8.55 TiB) before ZFS overhead**.

| Data vdev | JBOD A bay | JBOD B bay | Nominal capacity |
| --- | --- | --- | --- |
| SATA 1 | A2 | B1 | 1 TB |
| SATA 2 | A7 | B2 | 1 TB |
| SATA 3 | A9 | B9 | 1 TB |
| SATA 4 | A10 | B12 | 1 TB |
| SATA 5 | A12 | B18 | 1 TB |
| SATA 6 | A14 | B21 | 1 TB |
| SATA 7 | A16 | B22 | 1 TB |
| SAS 1 | A6 | B19 | 600 GB |
| SAS 2 | A11 | B17 | 600 GB |
| SAS 3 | A17 | B14 | 600 GB |
| SAS 4 | A20 | B3 | 600 GB |

**A22** and **B16** were reserved as 1 TB replacements for their respective shelves and passed extended SMART tests. The proposal excludes both from the capacity calculation. TrueNAS shows two spares. A UUID-to-bay cross-check is still needed to confirm that they are A22 and B16 and that every mirror spans the intended bays. See the [disk inventory](disk-inventory.md) and [SMART test results](smart-test-results.md) before selecting any drives.

The [previous pool design](../previous-project/documentation/truenas-nfs.md#storage-pool) used six four-disk mirrors. The plan above was drawn up from the Phase 2 bay map and SMART results.

## Drives excluded from the design

| Bay | Reason |
| --- | --- |
| A1 | SMART predicts failure. 612 grown defects, 1 uncorrected read and 56 uncorrected verify errors, plus two failed long self-tests. |
| A3 | One reallocated sector, 24 reported uncorrectable errors and 26 ATA error-log entries in both full reports. The latest long test completed. |
| A5 | Repeated self-test failures. The follow-up long test failed at LBA 4,206,674 at 57,829 power-on hours. Previously recorded 2 uncorrected writes and 9 uncorrected verify errors. |
| A8 | 106 grown defects and 1 uncorrected verify error in the original SMART report. Excluded from the new test batch. |
| A13 | 76 grown defects and 19 uncorrected writes in the original SMART report. Excluded from the new test batch. |
| A18 | 95 grown defects, unchanged after the long test. Held out by choice in favour of drives with fewer recorded defects. |
| A19 | 276 grown defects and 1 uncorrected error each for read, write and verify in the original SMART report. Excluded from the new test batch. |
| A24 | Baseline showed 8 grown defects and zero reported uncorrected errors. The after-test identity query and direct SCSI inquiry on the mapped bay failed with I/O errors. The long-test result is unverified. Isolate the drive, caddy and bay before reconsidering it. |
| B4 | 45 grown defects and 1 uncorrected verify error in both full reports. The latest long test completed, and the previous verify error remains recorded. |
| B6 | 36 grown defects, 9 uncorrected verify errors and five failed self-tests in the original SMART report. |
| B8 | 197 grown defects, 4 uncorrected reads and 5 uncorrected verify errors, plus three failed long self-tests in the original SMART report. |
| B10 | 89 grown defects, unchanged after the long test. Held out by choice in favour of drives with fewer recorded defects. |
| B15 | 129 grown defects, unchanged after the long test. Held out by choice in favour of drives with fewer recorded defects. |

The earlier 0 B SAS drive was removed. It reported no usable capacity and a mandatory SMART command failed.
