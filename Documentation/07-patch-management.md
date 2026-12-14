
# 07 — Patch Management

[← Project overview](../README.md) · [Previous: Host firewall](06-host-firewall.md)

**Status:** Automatic update scheduling verified; automatic reboot prevention configured. Ongoing patch compliance requires monitoring.

## Objective

Reduce exposure to known operating system vulnerabilities by automating Ubuntu security updates while maintaining control over server reboots and production availability.

## Implementation

Ubuntu 26.04.1 LTS already included the `unattended-upgrades` package. I verified the installed package, APT timers and periodic update settings instead of reinstalling an existing service.

```bash
dpkg -l unattended-upgrades
systemctl list-timers 'apt-daily*'
cat /etc/apt/apt.conf.d/20auto-upgrades
```

The following configuration was present:

```text
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
```

These settings enable daily package-list refresh and unattended upgrade processing. The packages eligible for automatic installation depend on the configured allowed origins.

### Controlled Reboots

Because the server will host Nextcloud and MariaDB, I disabled automatic reboots through a separate APT configuration file. This allows planned maintenance without unexpected service interruptions.

```bash
echo 'Unattended-Upgrade::Automatic-Reboot "false";' | sudo tee /etc/apt/apt.conf.d/99-local-no-auto-reboot
```

## Troubleshooting

The initial configuration placed the semicolon inside the quoted value (`"false;"`), resulting in an APT syntax error: `Extra junk at end of file`.

I corrected the syntax by placing the semicolon outside the quotation marks, then successfully ran `apt update` to confirm that APT could read its configuration again.

## Validation

```bash
apt-config dump | grep -i 'Automatic-Reboot'
sudo apt update
```

| Verification | Observed result |
|---|---|
| `unattended-upgrades` package | Installed |
| `apt-daily.timer` | Scheduled |
| `apt-daily-upgrade.timer` | Scheduled |
| Periodic update settings | Enabled |
| Automatic reboot override | Configured to `false` |
| APT repository refresh after correction | Successful |

## Ongoing Maintenance

The following commands support manual package maintenance and reboot planning:

```bash
sudo apt update
sudo apt upgrade
if [ -f /var/run/reboot-required ]; then
    echo "Reboot required"
fi
```

Review pending upgrades and unattended-upgrade logs periodically (`/var/log/unattended-upgrades/`). Schedule required reboots, then verify storage mounts and application availability.

## Security Considerations and Limitations

Automatic patching reduces exposure to known vulnerabilities but does not guarantee that all vulnerabilities are remediated. Disabling automatic reboots requires manual follow-through when updated components need a restart.

The timers and configuration were verified, but an actual unattended security package installation and its allowed origins were not independently audited. Completion of all pending manual upgrades was not documented. Docker's third-party packages and container images require separate update management; host APT updates do not update running Nextcloud container images.

**Security principles:** Vulnerability management, preventive controls, availability and defense in depth.

[Next: Docker installation](08-docker-installation.md)
