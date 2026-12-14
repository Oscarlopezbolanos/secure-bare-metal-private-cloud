[01-hardware-validation.md](https://github.com/user-attachments/files/36300546/01-hardware-validation.md)
# 01 — Hardware Validation and Storage Risk Assessment

[← Back to project overview](../README.md)

| Field | Details |
|---|---|
| Project | Secure Bare-Metal Private Cloud |
| Validation dates | December 11–12, 2026 |
| Phase | Pre-production infrastructure validation |
| Status | Initial hardware screening completed; unreliable HDD removed |
| Author | Oscar Lopez Bolanos |

## 1. Objective

Before migrating my existing Nextcloud deployment from a virtual machine to a dedicated physical Ubuntu server, I evaluated the hardware for stability, thermal behavior, and storage reliability.

The purpose was to identify potential infrastructure failures before introducing production data. This was especially important because the new server is intended to operate continuously and store personal files, application configuration, and database records.

The validation focused on the following security and operational objectives:

- **Integrity:** Reduce the risk of data corruption caused by unreliable memory or storage.
- **Availability:** Identify hardware instability that could interrupt private cloud services.
- **Risk management:** Exclude hardware that fails reliability checks before production deployment.
- **Evidence-based validation:** Record diagnostic results rather than relying on assumptions about hardware health.

## 2. Hardware Inventory

| Component | Specification | Deployment decision |
|---|---|---|
| Processor | AMD Ryzen 5 3400G | Retained |
| Memory | 16 GB RAM | Retained |
| Motherboard | Gigabyte B450M DS3H | Retained |
| Graphics card | NVIDIA GeForce RTX 3060 | Retained |
| System SSD | 1 TB PCIe NVMe SSD | Ubuntu and application infrastructure |
| Data SSD | 2 TB Fanxiang S101 SATA SSD | Dedicated Nextcloud data storage |
| Mechanical HDD | 1 TB Seagate BarraCuda, ST1000DM010-2EP102, 7200 RPM | Removed following diagnostic failures |
| Power supply | Model and wattage not documented | No dedicated combined-load test documented |

Windows was used for the initial CPU, memory, and GPU stress tests before installing Ubuntu Desktop 26.04.1 LTS. Storage diagnostics continued after the Ubuntu installation.

## 3. Testing Methodology and Results

| Test | Tool | Duration / scope | Observed result | Assessment |
|---|---|---|---|---|
| Memory diagnostic | Windows Memory Diagnostic | Completed diagnostic | No errors detected (Event ID 1201) | PASS |
| CPU and memory stress | OCCT 13.1.10 | 60 minutes | No errors; maximum CPU temperature 65°C | PASS |
| GPU stress | OCCT 3D Standard | 30 minutes | No errors; approximately 74°C near the end of the test | PASS |
| Dedicated memory stress | OCCT Memory | 30 minutes | No errors; 817 cycles completed | PASS |
| SATA SSD health assessment | smartctl | SMART attributes and error log | Overall health PASSED; no errors logged | PASS |
| SATA SSD extended self-test | smartctl | Extended offline test | Completed without error; 0% remaining | PASS |
| Mechanical HDD short self-test | smartctl | Short offline test (existing log entry) | Completed without error | PASS — limited scope |
| Mechanical HDD extended self-test | smartctl | Extended offline test | Completed: read failure; 90% remaining | FAIL |
| Mechanical HDD write operation | Linux disk preparation | Attempted full-device overwrite | I/O errors; successful completion not established | FAIL |
| NVMe extended health test | — | Not documented | No dedicated SMART or extended test result available | NOT VERIFIED |
| Dedicated power supply test | — | Not documented | No combined CPU/GPU power stress result available | NOT VERIFIED |

PASS indicates that the specific recorded test completed without detecting an error. It does not guarantee future hardware reliability or certify the entire system.

## 4. CPU, Memory, and GPU Validation

### 4.1 Windows Memory Diagnostic

I ran Windows Memory Diagnostic and retrieved the result from the Windows System event log using PowerShell:

```powershell
Get-WinEvent -FilterHashtable @{LogName='System'; ProviderName='Microsoft-Windows-MemoryDiagnostics-Results'} -MaxEvents 1 | Format-List TimeCreated, Id, Message
```

Recorded result:

```text
TimeCreated : 12/11/2026 11:59:44 AM
Id          : 1201
Message     : The Windows Memory Diagnostic tested the computer's memory and detected no errors.
```

No memory errors were detected during this diagnostic.

### 4.2 OCCT CPU and RAM Stress Test

I ran a one-hour combined CPU and RAM workload using OCCT.

| Parameter | Observed value |
|---|---|
| Test | CPU + RAM |
| Data set | Large |
| Mode | Normal |
| Load type | Variable |
| Instruction set | AVX2 |
| Threads | 8 |
| Test memory | 1,792 MB |
| Completed cycles | 11 |
| Average CPU temperature (Tctl/Tdie) | 59.09°C |
| Maximum CPU temperature (Tctl/Tdie) | 65°C |
| Result | No errors detected |

The system completed the scheduled workload without reported computation errors. The recorded temperatures did not indicate an obvious thermal problem during this test.

### 4.3 OCCT GPU Stress Test

The NVIDIA GeForce RTX 3060 was tested using OCCT 3D Standard with error detection enabled.

| Parameter | Observed value |
|---|---|
| Duration | 30 minutes |
| Shader complexity | 3 |
| Configured usage limit | 100% |
| GPU utilization near the end | 99% |
| GPU power near the end | Approximately 170 W |
| GPU temperature near the end | 74.1°C |
| Result | No errors detected |

The GPU sustained the recorded workload and completed the test without reported errors. The temperature shown is a near-end reading, not a verified maximum or hotspot temperature.

### 4.4 OCCT Dedicated Memory Test

A separate memory stress test was performed to supplement the Windows diagnostic and combined CPU/RAM test.

| Parameter | Observed value |
|---|---|
| Duration | 30 minutes |
| Threads | 8 |
| Memory allocated to test | 9,088 MB |
| Completed cycles | 817 |
| System memory utilization near the end | 85.4% |
| Result | No errors detected |

The test completed without reported memory errors. Because the test allocated only part of the installed RAM, this result should not be interpreted as exhaustive memory coverage.

## 5. Storage Diagnostics on Ubuntu

### 5.1 Disk Identification

Before modifying partitions or formatting storage, I identified the installed drives using their model, capacity, filesystem, and mount information.

```bash
lsblk -e 7 -o NAME,SIZE,MODEL,FSTYPE,LABEL,MOUNTPOINTS
```

During troubleshooting, the SATA drive names changed: the Seagate HDD was initially `/dev/sda`, but later appeared as `/dev/sdb`, while the Fanxiang SSD became `/dev/sda`.

This reinforced an important Linux administration practice: device names such as `/dev/sda` are not guaranteed to remain associated with the same physical disk across hardware or boot changes. A drive must be identified again before a destructive operation. Persistent filesystem mounts should use UUIDs or other stable identifiers.

For repeatable diagnostics, the following commands can be used after identifying the correct device:

```bash
# Read SMART health information and attributes.
sudo smartctl -a /dev/sdX

# Start an extended self-test.
sudo smartctl -t long /dev/sdX

# Retrieve the self-test results.
sudo smartctl -l selftest /dev/sdX
```

`/dev/sdX` is a placeholder, not a literal device name. These SMART commands do not erase user data. An extended test may take considerable time to finish.

### 5.2 Fanxiang S101 2 TB SATA SSD

| SMART observation | Recorded value |
|---|---|
| Overall health self-assessment | PASSED |
| Power-on hours before extended test | 3,275 |
| Reallocated sector count (attribute 5) | 0 |
| Program failure count (attribute 175) | 0 |
| Reported uncorrectable errors (attribute 187) | 0 |
| Temperature at inspection | 35°C |
| SMART error log | No errors logged |
| TRIM support | Available |
| Extended self-test | Completed without error |

Extended self-test evidence (selected fields):

```text
Test_Description   Status                    Remaining  LifeTime(hours)
Extended offline   Completed without error   00%        3277
```

The SSD was not listed in the installed smartctl drive database, so several vendor-specific attributes could not be interpreted confidently. I did not use those unknown raw values to estimate remaining drive life or endurance.

**Decision:** Retain the SSD and dedicate it to Nextcloud user data. The passing extended test supports this decision, with ongoing monitoring and independent backups still required.

## 6. Investigation: Unreliable 1 TB Seagate HDD

### 6.1 Initial Symptoms

During storage preparation, the Seagate HDD exhibited several unexpected behaviors:

- GNOME Disks reported that a filesystem could not be unmounted because the target was busy.
- A subsequent disk formatting attempt reported a synchronization timeout after the initial wipe.
- An attempted full-device zero overwrite ended with an input/output error.
- SMART commands initially failed to retrieve the device identity.
- Linux kernel logs showed failed write requests and repeated device communication failures.

The busy filesystem warning alone did not establish a hardware fault. The subsequent I/O and self-test failures were the decisive evidence.

### 6.2 Diagnostic Evidence

I inspected the partition state, disk signatures, kernel logs, and SMART information using commands such as:

```bash
sudo fdisk -l /dev/sdX
sudo wipefs -n /dev/sdX
sudo dmesg -T | grep -iE 'I/O error|failed|reset|DID_BAD_TARGET' | tail -60
sudo smartctl -a /dev/sdX
```

Selected kernel log messages:

```text
Buffer I/O error on dev sda, ... lost async page write
I/O error, dev sda, ... (WRITE)
FAILED Result: hostbyte=DID_BAD_TARGET driverbyte=DRIVER_OK
```

At the time these logs were captured, `sda` referred to the Seagate HDD. Later diagnostics identified the same physical drive as `sdb`.

SMART communication eventually became available, and the following values were recorded:

| SMART observation | Recorded value |
|---|---|
| Overall health self-assessment | PASSED |
| Power-on hours | 6,883 |
| Reallocated sector count | 0 |
| Runtime bad block count (attribute 183) | 1 |
| Command timeout (attribute 188, displayed raw fields) | 2 5 5 |
| Current pending sectors | 0 |
| Offline uncorrectable sectors | 0 |
| UDMA CRC error count | 0 |
| SMART error log | No errors logged |

Despite reporting an overall SMART health status of PASSED, the drive failed its extended self-test.

```text
Test_Description   Status                    Remaining  LifeTime(hours)  LBA_of_first_error
Extended offline   Completed: read failure   90%        6883             32589784
```

The `90%` value represents the portion of the self-test remaining when the failure occurred. It does not represent disk health, a passing score, or the percentage of the disk that was proven defective.

### 6.3 Risk Assessment and Remediation

| Finding | Operational risk | Decision |
|---|---|---|
| Write I/O errors | Incomplete writes and potential data loss | Do not use for production data |
| Failed device identity requests | Storage communication instability | Do not rely on drive availability |
| Extended SMART read failure | Unreadable data and unreliable recovery | Do not use for backups |
| Overall SMART status still PASSED | False confidence if used as the only diagnostic | Evaluate test results and operating system logs together |

**Qualitative risk rating: High.** This is a project-level assessment of the potential impact on data integrity and service availability, not a formal CVSS or measured failure-probability score.

I removed the unreliable HDD from the server instead of accepting the risk of using it for production data or backups. A subsequent disk inventory confirmed that only the NVMe system SSD and the Fanxiang data SSD remained visible.

The precise physical root cause was not conclusively isolated. The evidence demonstrates unreliable storage operation, but does not fully distinguish between media failure, drive electronics, or the SATA/power connection path. The failed overwrite also means that complete data sanitization of the removed HDD was not verified.

## 7. Final Storage Architecture

| Drive | Filesystem / location | Intended role |
|---|---|---|
| 1 TB NVMe SSD | ext4, `/` | Ubuntu, Docker Engine, application files, and MariaDB |
| 2 TB Fanxiang SATA SSD | ext4, `/srv/nextcloud-data` | Nextcloud production user data |
| 1 TB Seagate HDD | Removed from deployment | Not trusted with production or backup data |

The new server separates application storage from user data. This simplifies future operating system maintenance and data recovery, but the two internal SSDs do not constitute independent backups of one another.

Independent encrypted backups to a separate Windows workstation and a removable offline drive are planned. Those controls are documented as pending, not completed.

## 8. Evidence Inventory

The following evidence was collected during testing. Suggested repository filenames are listed for organizing sanitized screenshots under `evidence/hardware-tests/`. Image files are not embedded in this document yet.

| Evidence ID | Suggested filename | What it demonstrates |
|---|---|---|
| HW-01 | `01-windows-memory-diagnostic.png` | Event ID 1201; no memory errors detected |
| HW-02 | `02-occt-cpu-ram-completed.png` | 60-minute CPU/RAM stress test and recorded temperatures |
| HW-03 | `03-occt-gpu-under-load.png` | GPU utilization, temperature, and power under load |
| HW-04 | `04-occt-gpu-completed.png` | 30-minute GPU test completed without errors |
| HW-05 | `05-occt-memory-completed.png` | 30-minute memory test and 817 completed cycles |
| HW-06 | `06-hdd-write-io-error.png` | Failed disk overwrite |
| HW-07 | `07-hdd-kernel-io-errors.png` | Kernel-level write and communication failures |
| HW-08 | `08-hdd-smart-health.png` | Overall SMART pass despite concerning diagnostics |
| HW-09 | `09-ssd-smart-health.png` | SATA SSD SMART health and attributes |
| HW-10 | `10-smart-extended-test-comparison.png` | HDD read failure versus SSD successful extended self-test |
| HW-11 | `11-final-disk-inventory.png` | HDD excluded and dedicated SSD mounted |

Before publishing screenshots, remove usernames, serial numbers, unique disk identifiers, MAC addresses, network details, and any unrelated desktop content. Preserve the test results and relevant diagnostic fields.

## 9. Limitations and Follow-up Actions

- The initial stress tests are finite workloads, not a guarantee of continuous 24/7 stability.
- A dedicated NVMe SMART assessment and combined CPU/GPU power supply stress test are not documented.
- The GPU temperature recorded near the end of its test is not a verified maximum.
- SSD vendor-specific attributes require manufacturer-specific interpretation.
- Periodic disk health monitoring, power recovery configuration, independent backups, and restoration testing remain follow-up activities.

## 10. Conclusion

The initial hardware validation established a useful baseline for the bare-metal private cloud deployment. The CPU, RAM, GPU, and retained SATA SSD completed their recorded tests without errors. The mechanical HDD failed its extended self-test and showed write and communication failures, so it was removed before production data migration.

The key lesson was that a successful summary health indicator is not sufficient evidence of reliability. The investigation combined stress testing, operating system logs, SMART attributes, and extended self-test results to support a risk-based deployment decision.

This phase demonstrates infrastructure risk identification, diagnostic troubleshooting, evidence-based validation, and protection of the confidentiality, integrity, and availability objectives of the private cloud. The retained hardware was accepted for continued setup, subject to the documented limitations and additional reliability controls before production use.
