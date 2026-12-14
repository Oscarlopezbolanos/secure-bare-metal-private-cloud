
# 03 — Storage Configuration

[← Project overview](../README.md) · [Previous: Ubuntu installation](02-ubuntu-installation.md)

**Status:** Storage configured and mounted; Docker startup dependency verified.

## Objective

Separate the operating system and application infrastructure from Nextcloud user data to simplify storage expansion, maintenance, and disaster recovery.

## Storage Architecture

| Drive | Purpose | Status |
|---|---|---|
| 1 TB NVMe SSD | Ubuntu, Docker, application files and database | Ubuntu operational; application migration pending |
| 2 TB Fanxiang S101 SATA SSD | Nextcloud user data | Formatted and mounted |
| 1 TB Seagate HDD | Originally considered for additional storage | Removed after diagnostic failures |
| Windows backup drives | Independent daily and offline backups | Planned |

## Disk Preparation

After the extended SMART test on the SATA SSD completed without errors, I prepared a GPT partition spanning the drive and formatted it as ext4. I verified the device model before formatting because Linux device names changed during troubleshooting.

```bash
lsblk -e 7 -o NAME,SIZE,MODEL,FSTYPE,LABEL,MOUNTPOINTS
sudo mkfs.ext4 -m 0 -L NEXTCLOUD_DATA /dev/sda1
```

The `-m 0` option removes the default reserved-block allocation on this dedicated data filesystem. It is not used for the Ubuntu root filesystem.

> Formatting destroys existing filesystem data. `/dev/sda1` was the verified SATA SSD partition at the time of deployment; device names may differ on other systems.

## Persistent Mount Configuration

I created a dedicated mount point and configured `/etc/fstab` using the filesystem UUID rather than the changeable device name.

```bash
sudo mkdir -p /srv/nextcloud-data
sudo blkid /dev/sda1
sudo cp /etc/fstab /etc/fstab.backup
sudo nano /etc/fstab
```

The following entry illustrates the configuration with the actual UUID omitted:

```fstab
UUID=<filesystem-uuid> /srv/nextcloud-data ext4 defaults 0 2
```

I validated and mounted the filesystem:

```bash
sudo findmnt --verify
sudo systemctl daemon-reload
sudo mount /srv/nextcloud-data
df -h /srv/nextcloud-data
```

The SSD was mounted successfully with approximately 1.9 TiB available and was subsequently confirmed mounted after a reboot.

## Docker Storage Protection

An unavailable data drive could cause Docker to write into the underlying mount directory on the system SSD. To mitigate this risk, I configured a systemd drop-in at `/etc/systemd/system/docker.service.d/storage-protection.conf`:

```ini
[Unit]
RequiresMountsFor=/srv/nextcloud-data
AssertPathIsMountPoint=/srv/nextcloud-data
```

After correcting an initial formatting error, I reloaded systemd, restarted Docker, and verified the configuration:

```bash
systemctl show docker.service -p RequiresMountsFor -p LoadState -p NeedDaemonReload
```

```text
RequiresMountsFor=/srv/nextcloud-data
LoadState=loaded
NeedDaemonReload=no
```

The Docker `hello-world` container also ran successfully.

## Validation and Remaining Risks

| Control | Result |
|---|---|
| SATA SSD extended SMART test | Passed |
| ext4 formatting and persistent mount | Verified |
| Docker mount dependency | Loaded successfully |
| Docker operation with SSD mounted | Passed |
| Simulated SSD mount failure | Not yet tested |
| Independent backups and restore testing | Pending |

The mount safeguard applies to the entire Docker service, not just Nextcloud. It protects startup but is not a guarantee against runtime disk failures. Separate disks are not a substitute for backups, and the data SSD is not encrypted at rest.

**Security principles:** Availability, data integrity, fail-safe startup, and risk mitigation.

[Next: Network configuration](04-network-configuration.md)
