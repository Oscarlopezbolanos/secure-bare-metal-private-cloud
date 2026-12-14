
# 04 — Network Configuration

[← Project overview](../README.md) · [Previous: Storage configuration](03-storage-configuration.md)

**Status:** LAN connectivity, DHCP reservation and local SSH access verified. Public service migration pending.

## Objective

Establish reliable network connectivity and a consistent server address while limiting remote administration exposure. The server will host Nextcloud after migration from the existing virtual machine.

## Network Architecture

| Component | Configuration |
|---|---|
| Ubuntu server | `homelab-server` |
| Network connection | Wi-Fi (`wlp6s0`) |
| IPv4 assignment | Router-based DHCP reservation |
| Default gateway | Home router (Spectrum) |
| Administration | SSH from authorized computers on the LAN |
| Remote administration | Existing Windows workstation as an intermediary |
| Public web access | TCP 80 and 443 planned for Caddy after migration |

Actual IP and MAC addresses are omitted from this public documentation.

## Network Identification and DHCP Reservation

I verified the active network interface, assigned address and default route using:

```bash
ip addr
ip route
```

The server received its IPv4 address through DHCP. To prevent address changes from disrupting SSH access, backups and future port forwarding, I enabled **Reserve IP Address** in the Spectrum router management application.

The router initially identified the device as Windows, reflecting its previous operating system. I matched the MAC address against the Ubuntu Wi-Fi interface before enabling the reservation, ensuring the correct device was selected.

This approach maintains centralized IP address management without manually assigning a static address inside Ubuntu.

## Remote Administration

I verified SSH access from the Windows desktop and both operating systems on a dual-boot laptop (Windows and Kali Linux). SSH key authentication and host firewall configuration are documented separately.

For administration outside the home, I elected to use the Windows workstation's existing remote-access setup rather than install Tailscale or RustDesk on the Ubuntu server.

```mermaid
flowchart TD
    A[Remote administrator] -->|Existing remote access| B[Windows workstation]
    B -->|SSH over home LAN| C[Ubuntu server]
    D[Windows / Kali laptop] -->|SSH over home LAN| C
```

No new router port forwarding was configured for the Ubuntu server during this phase.

## Validation

After rebooting Ubuntu, I reconnected through SSH and checked the reserved address:

```bash
ip -4 addr show wlp6s0
```

| Test | Result |
|---|---|
| Wi-Fi interface active | Passed |
| Reserved IPv4 address retained after reboot | Passed |
| SSH access from Windows desktop | Passed |
| SSH access from Kali and Windows laptop | Passed |
| Remote administration through intermediary | Selected architecture; end-to-end external test not documented |

The address remained marked `dynamic`, which is expected because the reservation is managed by the DHCP server.

## Security Considerations and Limitations

The host firewall limits SSH to the local IPv4 subnet. Remote access through the workstation avoids adding remote-access software directly to the Ubuntu server, but introduces a dependency on that workstation remaining available and secure.

The devices currently share a LAN without dedicated VLAN segmentation. A compromised authorized workstation could misuse active SSH sessions or available credentials. Wi-Fi reliability and external access will require further validation before production cutover.

**Security principles:** Attack surface reduction, least privilege, availability, and defense in depth.

[Next: SSH hardening](05-ssh-hardening.md)
