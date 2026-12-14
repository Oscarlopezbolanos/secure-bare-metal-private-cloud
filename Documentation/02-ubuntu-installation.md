
# 02 — Ubuntu Installation and Boot Troubleshooting

[← Back to project overview](../README.md) · [Previous: Hardware validation](01-hardware-validation.md)

| Field | Details |
|---|---|
| Project | Secure Bare-Metal Private Cloud |
| Installation date | December 11, 2026 |
| Phase | Bare-metal operating system deployment |
| Operating system | Ubuntu Desktop 26.04.1 LTS |
| Status | Installation completed; initial boot and system checks successful |
| Author | Oscar Lopez Bolanos |

## 1. Objective

After completing the initial CPU, memory, and GPU diagnostics, I installed Ubuntu on a dedicated physical server to provide the foundation for migrating my existing Docker-based Nextcloud private cloud from a virtual machine.

The objective was to establish a clean operating system without carrying over the previous Windows installation or unnecessary virtual machine components. The original production Nextcloud VM remained separate and was not modified during the operating system installation.

The installation focused on the following requirements:

- Establish a stable Linux environment for Docker, Nextcloud, MariaDB, Redis, and Caddy.
- Install the operating system on a dedicated NVMe SSD, leaving the other drives available for separate storage preparation and diagnostics.
- Resolve boot-media problems before making destructive changes to internal disks.
- Support local graphical administration and remote command-line administration.
- Prepare the system for continuous operation, patch management, and subsequent security hardening.

## 2. Installation Environment

| Component | Specification / decision |
|---|---|
| Processor | AMD Ryzen 5 3400G (x86-64) |
| Motherboard | Gigabyte B450M DS3H |
| Memory | 16 GB RAM |
| Graphics | NVIDIA GeForce RTX 3060 |
| Installation target | 1 TB PCIe NVMe SSD |
| Additional storage at installation | 2 TB Fanxiang S101 SATA SSD and 1 TB Seagate HDD |
| Operating system image | Ubuntu Desktop 26.04.1 LTS |
| Installation method | Bootable USB, interactive installation |
| Successful USB imaging tool | Balena Etcher |
| Observed firmware boot mode | Legacy BIOS |
| Root filesystem | ext4 |
| Full-disk encryption | Not configured |

Ubuntu Desktop was selected for this deployment rather than a command-line-only Ubuntu Server installation. The original Nextcloud VM provided a command-line environment, while the physical server offers a graphical desktop for local administration as well as terminal and SSH access.

The graphical environment is a usability choice, not a requirement for running Nextcloud. Docker-based services can operate independently of a logged-in desktop session. The desktop also introduces additional packages, resource consumption, and potential attack surface compared with a minimal server installation; this trade-off is accepted for the current deployment.

## 3. Bootable USB Troubleshooting

### 3.1 Initial Failure: Unexpected GRUB Command Prompt

The initial attempt to boot the Ubuntu installation media did not launch the expected installer. Instead, the system displayed a GNU GRUB command prompt with a Kali-associated version string:

```text
GNU GRUB version 2.14-2+kali1
Minimal BASH-like line editing is supported ...
grub>
```

The USB drive had previously been used during Linux installation work. The presence of a Kali-associated GRUB build suggested that the bootloader or boot media did not correspond to the expected Ubuntu installer.

This was investigated as a boot-media and bootloader problem rather than immediately assuming that the CPU, RAM, or internal NVMe SSD was defective.

### 3.2 GRUB Diagnostic Commands

I inspected GRUB's environment and the storage devices visible to the bootloader.

```text
echo $cmdpath
echo $prefix
echo $root
ls
ls -l
```

The recorded results included:

| Diagnostic | Observation |
|---|---|
| `echo $cmdpath` | No value displayed |
| `echo $prefix` | `(hd0,gpt1)/boot/grub` |
| `echo $root` | `hd0,gpt1` |
| `ls` | Multiple disks and partitions visible to GRUB |
| `ls -l` | `hd0` approximately 15,155,200 KiB; `hd0,gpt1` identified as FAT |

The approximately 15 GB device was consistent with the USB installation media. Its first partition was approximately 1 GiB and contained a FAT filesystem.

I inspected the root partition and attempted to locate the bootloader configuration and installation-media metadata:

```text
ls (hd0,gpt1)/
ls (hd0,gpt1)/boot/grub/
cat (hd0,gpt1)/.disk/info
```

The directory listing observed during troubleshooting included:

```text
System Volume Information/ efi/ autorun.inf autorun.ico
```

The `/boot/grub/` directory and `/.disk/info` path were not found. The recorded metadata-path check used `ls` rather than `cat`; the latter is shown above as a repeatable read-only command for displaying a metadata file if it exists.

Earlier attempts to inspect `(hd3,gpt1)` failed because GRUB identified `hd3` as having `msdos` partitions, not GPT partitions. An attempt to run `info` also failed because that command was not available in the current GRUB environment.

These findings established that the bootloader could access a FAT partition but could not locate the expected files at the configured GRUB path. They did not establish the exact ISO contents or prove precisely why the original boot media failed.

### 3.3 Remediation: Recreate the Installation Media

After unsuccessful boot attempts, I switched to Balena Etcher to write the Ubuntu installation image to the USB drive. An initial interaction with Etcher's file-selection interface did not respond as expected, but the subsequent imaging attempt was successful.

The successful process was:

1. Select the Ubuntu ISO using **Flash from file**.
2. Select the intended USB drive as the target.
3. Flash the installation image to the USB drive.
4. Boot the physical server from the prepared media.
5. Confirm that the Ubuntu splash screen and graphical installer load.

> **Safety note:** Flashing an ISO overwrites the selected USB drive. Always verify its identity and capacity before writing an image. Internal production disks must not be selected as the imaging target.

After recreating the media, the system displayed the Ubuntu 26.04 splash screen and progressed to the graphical installer. This was the first successful installer boot documented in the troubleshooting sequence.

**Root cause assessment:** The evidence supports a problem with the previous boot media or bootloader configuration. The successful Etcher flash resolved the immediate issue, but the exact original failure mechanism and ISO checksum were not documented. It would be inaccurate to claim that a particular imaging utility or a defective USB drive was conclusively responsible.

## 4. Ubuntu Installation Procedure

### 4.1 Installation Type

I selected **Interactive installation** in the Ubuntu installer. This provided a guided installation process and allowed the installation target to be reviewed manually.

An automated installation file and Landscape-managed deployment were not used because this was a single physical homelab server rather than a standardized fleet deployment.

### 4.2 Disk Selection

The installer offered three disk configuration methods: installing alongside an existing operating system, erasing a disk and installing Ubuntu, or manually configuring partitions.

I selected **Erase disk and install Ubuntu** and chose the following target:

| Installer field | Selected value |
|---|---|
| Device | `nvme0n1` |
| Displayed capacity | 1.02 TB |
| Intended role | Ubuntu and application infrastructure |
| Installation approach | Clean installation; no dual boot on the system SSD |

The other SATA drives were not selected for installation. The installer operation was destructive to the selected NVMe disk, so identifying the intended device was essential.

### 4.3 Encryption Decision

Full-disk encryption was not configured on the system SSD. The installation used a directly mounted ext4 root partition.

The operational benefit is that the server can boot without requiring an administrator to enter a disk-encryption passphrase at the physical console. This supports the intended unattended operation and future power-recovery configuration.

The trade-off is reduced confidentiality if someone obtains physical access to the disks. SSH authentication and firewall rules protect network access, but they do not protect an unencrypted disk removed from the server. Encryption of the planned backup repositories is a separate control and does not encrypt production storage.

Disk encryption and an appropriate unattended-unlock strategy remain possible future improvements if the threat model changes.

### 4.4 Installation Completion

The graphical installer reported:

```text
Ubuntu 26.04.1 LTS is installed and ready to use
```

The system was restarted into the installed Ubuntu environment. The desktop and terminal were subsequently available for initial configuration and storage inspection.

## 5. Post-Installation Verification

### 5.1 Disk and Filesystem Inventory

I inspected the disks and mount points using `lsblk` and the graphical GNOME Disks utility.

```bash
lsblk -o NAME,SIZE,MODEL,FSTYPE,MOUNTPOINTS
```

Selected results from the initial inventory:

| Device | Size reported by Linux | Filesystem / mount | Interpretation |
|---|---|---|---|
| `nvme0n1` | 953.9 GiB | GPT disk | Selected system SSD |
| `nvme0n1p1` | 1 MiB | BIOS Boot partition | Bootloader support for Legacy BIOS on GPT |
| `nvme0n1p2` | 953.9 GiB (rounded) | ext4, `/` | Ubuntu root filesystem |
| `sda` | 931.5 GiB | Existing NTFS partitions | Seagate HDD, not yet repurposed |
| `sdb` | 1.9 TiB | Existing FAT/NTFS partitions | Fanxiang SATA SSD, not yet repurposed |

The system SSD was mounted as `/`, while the additional disks were still detected with their previous partitions. This confirmed that the Ubuntu operating system was installed on the intended NVMe drive and that the other storage devices remained available for later preparation.

The SATA device names shown here are historical observations. They changed during subsequent troubleshooting and must not be assumed to identify the same disk in future commands. The HDD was later removed after failing reliability tests, as documented in [Hardware validation](01-hardware-validation.md).

An initial attempt to display a custom `lsblk` column list failed because the list was entered incorrectly. The simplified command below succeeded and confirmed the disk inventory:

```bash
lsblk -e 7
```

The `-e 7` option excludes loop devices, making the physical storage inventory easier to read on an Ubuntu Desktop system with Snap packages.

### 5.2 Firmware Boot Mode

I checked whether the running system had been booted in UEFI mode:

```bash
[ -d /sys/firmware/efi ] && echo "UEFI" || echo "Legacy BIOS"
```

Observed result:

```text
Legacy BIOS
```

The GPT partition table and the 1 MiB BIOS Boot partition shown in GNOME Disks were consistent with this result.

The installed system is operational in Legacy BIOS mode. UEFI and Secure Boot were not configured or validated for this deployment. A future UEFI migration could provide a foundation for Secure Boot and improved boot-chain integrity, but would require careful planning and verification rather than simply changing firmware mode on the existing installation.

### 5.3 Operating System and Kernel

The later successful SSH login banner confirmed the installed release and running kernel:

```text
Ubuntu 26.04.1 LTS (GNU/Linux 7.0.0-48-generic x86_64)
```

The following commands can be used to repeat the release, kernel, and root-filesystem checks. They are reference commands; their exact output was not captured separately during this phase.

```bash
cat /etc/os-release
uname -r
findmnt /
df -h /
```

### 5.4 Initial Power Management Configuration

Because the system is intended to operate as a continuously available private cloud, automatic suspension was disabled in Ubuntu's **Settings → Power** panel.

| Setting | Recorded state |
|---|---|
| Power mode | Balanced |
| Automatic screen blank | Enabled |
| Screen blank delay | 10 minutes |
| Automatic suspend | Disabled |
| Power button behavior | Power Off |

Screen blanking was retained because turning off the display does not suspend the host or intentionally stop its background services. Automatic recovery after an AC power failure is a separate firmware-level setting and had not yet been configured or validated.

The power settings were checked through the graphical interface; a long-duration unattended operation test was not recorded at this stage.

## 6. Installation Validation Summary

| Validation check | Observed result | Assessment |
|---|---|---|
| Ubuntu USB boots into installer | Successful after Etcher flash | PASS |
| Correct operating system release | Ubuntu 26.04.1 LTS | PASS |
| Installation target | 1 TB NVMe SSD | PASS |
| Installed operating system boot | Desktop and terminal accessible | PASS |
| Root filesystem | ext4 mounted at `/` | PASS |
| Additional drives detected | Both SATA drives visible before later preparation | PASS |
| Boot mode identification | Legacy BIOS | VERIFIED |
| Automatic suspension | Disabled in graphical settings | CONFIGURED |
| ISO checksum/signature verification | No recorded result | NOT VERIFIED |
| UEFI/Secure Boot | Legacy installation; no UEFI Secure Boot validation | NOT IMPLEMENTED |
| Full-disk encryption | Not configured | ACCEPTED TRADE-OFF |
| Automatic restart after power loss | No completed firmware test recorded | PENDING |

The successful operating system boot establishes a functional installation baseline. It does not independently validate the integrity of the downloaded ISO, the physical reliability of every disk, or the security of the final application deployment.

## 7. Security and Operational Risk Assessment

| Risk / consideration | Mitigation or deployment decision | Remaining limitation |
|---|---|---|
| Unexpected bootloader or incomplete installation media | Recreated the USB and verified the Ubuntu installer boot | Original failure mechanism and ISO authenticity not conclusively verified |
| Accidental disk overwrite | Identified the intended NVMe by capacity and device name before installation | Destructive operations still require fresh device verification |
| Physical access to production disks | Accepted unencrypted installation for operational simplicity | Data at rest is not protected by full-disk encryption |
| Boot-chain tampering | Boot mode documented | UEFI Secure Boot not active for the current Legacy BIOS installation |
| Service interruption due to inactivity | Automatic suspension disabled | Unattended operation and power-loss recovery require further testing |
| Additional desktop attack surface | Retain desktop for administration; apply subsequent firewall and patch controls | More installed components than a minimal server image |

For a future installation, I would also verify the ISO against the publisher's authenticated checksum before flashing it and record that result in the evidence set.

## 8. Evidence Inventory

The following screenshots were collected during the installation and initial validation. Suggested filenames are provided for organizing sanitized evidence under `evidence/installation-tests/`. The images have not been copied into the repository or embedded in this document.

| Evidence ID | Suggested filename | What it demonstrates |
|---|---|---|
| OS-01 | `01-unexpected-kali-grub.jpg` | Unexpected GRUB command prompt and version string |
| OS-02 | `02-grub-environment-and-disk-inventory.jpg` | GRUB root, prefix, and visible devices |
| OS-03 | `03-grub-missing-boot-files.jpg` | FAT partition listing and missing expected paths |
| OS-04 | `04-balena-etcher-interface.jpg` | Alternative USB imaging tool used during troubleshooting |
| OS-05 | `05-ubuntu-successful-boot.jpg` | Ubuntu 26.04 splash screen after media recreation |
| OS-06 | `06-interactive-installation.jpg` | Interactive installation method |
| OS-07 | `07-erase-disk-selection.jpg` | Clean installation option selected for the deployment |
| OS-08 | `08-nvme-installation-target.jpg` | Correct NVMe device selected in the installer |
| OS-09 | `09-installation-complete.jpg` | Ubuntu 26.04.1 LTS installation confirmation |
| OS-10 | `10-post-install-disk-inventory.jpg` | Ubuntu root filesystem and additional physical disks |
| OS-11 | `11-legacy-bios-and-partition-layout.jpg` | Legacy BIOS detection and BIOS Boot partition evidence (use separate screenshots if needed) |
| OS-12 | `12-power-management.jpg` | Automatic suspension disabled |

Before uploading, redact usernames, device serial numbers, filesystem UUIDs, network addresses, and unrelated desktop content wherever they appear. Preserve the bootloader errors, installation choices, filesystem details, and validation results needed to support the findings.

## 9. Limitations and Follow-up Actions

- The original ISO hash and authenticated checksum verification were not recorded.
- The exact Etcher version, ISO filename, and initial USB failure mechanism were not documented.
- The system was installed in Legacy BIOS mode; UEFI and Secure Boot were not implemented.
- Full-disk encryption was not configured. Physical-access risks remain.
- Power-loss recovery, unattended operation, and comprehensive production recovery were not validated during installation.
- The initial operating system installation did not include Nextcloud migration, independent backups, or application-level hardening. These are separate deployment phases.

## 10. Conclusion

Ubuntu Desktop 26.04.1 LTS was successfully installed on the dedicated NVMe SSD after troubleshooting an unexpected Kali-associated GRUB prompt and recreating the bootable USB using Balena Etcher.

The post-installation checks confirmed the intended ext4 root filesystem, visibility of the additional drives, the Legacy BIOS boot mode, and the initial power management configuration. The graphical desktop and command-line environment were operational.

This phase demonstrates Linux deployment, bootloader troubleshooting, disk identification, evidence-based verification, and the evaluation of security and availability trade-offs. The operating system provides the foundation for the subsequent storage configuration, network administration, host hardening, and Docker infrastructure phases.
