# SMART test results

[Back to overview](../../README.md)

Use the [disk inventory](disk-inventory.md) to identify a drive by shelf and bay. Full SMART captures and serial numbers are held in the local project evidence archive.

## Extended SMART tests

The 18 December baseline covered **30 drives**. The later report contained **29 drives**, each with a fresh completed extended test. The compared reallocated-sector, pending-sector, uncorrectable-error, grown-defect and interface-error counters showed no increases where available. Seven previously failed or suspect SAS drives were skipped in that batch. The A24 result could not be collected because its inquiry failed.

SMART overall status can still show OK for a disk that has failed self-tests or logged uncorrected errors. I reviewed those records as well as the overall status before deciding which drives to use. See the [selection and exclusions](pool-layout-and-disk-selection.md) for the resulting pool choices.

| Bay | SMART health | Counters and errors | Latest extended test |
| --- | --- | --- | --- |
| A1 | Predicted failure | Grown 612, R/W/V 1 / 0 / 56, self-test failures 2, exit 136 | Skipped |
| A2 | PASSED | SATA reallocated / pending / offline uncorrectable 0 / 0 / 0 | Completed at 8,427 h |
| A3 | PASSED | 1 reallocated, 0 pending, 0 offline uncorrectable, 24 reported uncorrectable errors and 26 ATA errors in both full reports | Completed at 8,589 h |
| A5 | OK | Grown 111, R/W/V 0 / 2 / 9, self-test failures 2, exit 128 | Skipped |
| A6 | OK | SAS grown defects 0. Uncorrected R / W / V 0 / 0 / — | Completed at 60,052 h |
| A7 | PASSED | SATA reallocated / pending / offline uncorrectable 0 / — / 0 | Completed at 21,965 h |
| A8 | OK | Grown 106, R/W/V 0 / 0 / 1, self-test failures 0, exit 0 | Skipped |
| A9 | PASSED | SATA reallocated / pending / offline uncorrectable 0 / — / 0 | Completed at 8,494 h |
| A10 | PASSED | SATA reallocated / pending / offline uncorrectable 0 / 0 / 0 | Completed at 8,567 h |
| A11 | OK | SAS grown defects 0. Uncorrected R / W / V 0 / 0 / — | Completed at 60,052 h |
| A12 | PASSED | SATA reallocated / pending / offline uncorrectable 0 / 0 / 0 | Completed at 8,762 h |
| A13 | OK | Grown 76, R/W/V 0 / 19 / —, self-test failures 0, exit 0 | Skipped |
| A14 | PASSED | SATA reallocated / pending / offline uncorrectable 0 / 0 / 0 | Completed at 8,858 h |
| A16 | PASSED | SATA reallocated / pending / offline uncorrectable 0 / 0 / 0, raw attribute 200 rose from 5 to 6 | Completed at 47,599 h |
| A17 | OK | Grown defects 4. Uncorrected R / W / V 0 / 0 / — | Completed at 60,052 h |
| A18 | OK | Grown defects 95. Uncorrected R / W / V 0 / 0 / — | Completed at 60,052 h |
| A19 | OK | Grown 276, R/W/V 1 / 1 / 1, self-test failures 0, exit 0 | Skipped |
| A20 | OK | Grown defects 18. Uncorrected R / W / V 0 / 0 / — | Completed at 36,415 h |
| A22 | PASSED | SATA reallocated / pending / offline uncorrectable 0 / 0 / 0 | Completed at 8,565 h |
| A24 | OK | Grown defects 8. Uncorrected R / W / V 0 / 0 / 0 | Unverified. SCSI inquiry I/O errors. |
| B1 | PASSED | SATA reallocated / pending / offline uncorrectable 0 / 0 / 0 | Completed at 48,792 h |
| B2 | PASSED | SATA reallocated / pending / offline uncorrectable 0 / 0 / 0 | Completed at 8,607 h |
| B3 | OK | Grown defects 36. Uncorrected R / W / V 0 / 0 / — | Completed at 60,052 h |
| B4 | OK | Grown 45, R/W/V 0/0/1 in both full reports | Completed at 27,581 h |
| B6 | OK | Grown 36, R/W/V 0 / 0 / 9, self-test failures 5, exit 128 | Skipped |
| B8 | OK | Grown 197, R/W/V 4 / 0 / 5, self-test failures 3, exit 128 | Skipped |
| B9 | PASSED | SATA reallocated / pending / offline uncorrectable 0 / 0 / 0 | Completed at 8,760 h |
| B10 | OK | Grown defects 89. Uncorrected R / W / V 0 / 0 / — | Completed at 60,052 h |
| B12 | PASSED | SATA reallocated / pending / offline uncorrectable 0 / — / 0 | Completed at 8,496 h |
| B14 | OK | Grown defects 2. Uncorrected R / W / V 0 / 0 / — | Completed at 36,414 h |
| B15 | OK | Grown defects 129. Uncorrected R / W / V 0 / 0 / 0 | Completed at 60,051 h |
| B16 | PASSED | SATA reallocated / pending / offline uncorrectable 0 / 0 / 0 | Completed at 7,803 h |
| B17 | OK | Grown defects 14. Uncorrected R / W / V 0 / 0 / 0 | Completed at 25,809 h |
| B18 | PASSED | SATA reallocated / pending / offline uncorrectable 0 / — / 0 | Completed at 21,814 h |
| B19 | OK | SAS grown defects 0. Uncorrected R / W / V 0 / 0 / 0 | Completed at 29,833 h |
| B21 | PASSED | SATA reallocated / pending / offline uncorrectable 0 / — / 0 | Completed at 20,446 h |
| B22 | PASSED | SATA reallocated / pending / offline uncorrectable 0 / 0 / 0 | Completed at 7,996 h |
| Removed | Unavailable | 0 B, mandatory SMART command failure, exit 2 | - |

## Follow-up details

- **A16.** WD raw SMART attribute 200 rose from 5 to 6. The normalized value remained at 200, the ATA error log was empty, the sector counters stayed at zero and the long test completed.
- **A12, B9, B16 and B22.** Raw attribute 196 stayed unchanged and all four reported zero reallocated sectors in attribute 5. Raw ATA attribute encoding is vendor-specific.
- **A5.** A separate follow-up recorded a long-test failure at 57,829 power-on hours and LBA 4,206,674.
- **A24.** Direct SCSI inquiry requests for the drive mapped to this bay returned I/O errors, leaving its latest long-test result unknown.
