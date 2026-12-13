[README.md](https://github.com/user-attachments/files/36288257/README.md)
# Secure Bare-Metal Private Cloud

![Ubuntu](https://img.shields.io/badge/Ubuntu-26.04.1_LTS-E95420?logo=ubuntu&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-29.10.2-2496ED?logo=docker&logoColor=white)
![Security](https://img.shields.io/badge/Security-Defense_in_Depth-2E7D32)
![Status](https://img.shields.io/badge/Project-In_Progress-orange)

## Project Overview

This project documents the design, deployment, hardening, and security validation of a dedicated bare-metal Ubuntu server intended to host a self-managed Nextcloud private cloud.

The objective is to migrate an existing Docker-based Nextcloud deployment from a virtual machine to physical infrastructure while improving security, storage management, availability, and disaster recovery. The project follows a security-by-design approach: infrastructure controls are implemented and validated before production data is migrated or new services are exposed to the internet.

This project builds on my previous `nextcloud-homelab-backup-hardening` project, which focused on virtualized private cloud infrastructure, backup, and recovery.

**Current status (December 13, 2026):** The physical server is operational. Baseline host hardening, Docker installation, and IPv4 container firewall validation are complete. Nextcloud migration, backup automation, and continuous monitoring are pending. The original Nextcloud VM remains the production environment.

## Project Objectives

- Deploy and validate dedicated physical infrastructure for a private cloud.
- Reduce the attack surface and limit opportunities for unauthorized access and lateral movement.
- Separate application storage from production user data.
- Implement SSH key authentication, host firewall rules, and container-level network restrictions.
- Validate security controls through positive and negative connectivity tests and firewall evidence.
- Migrate the existing Nextcloud deployment without introducing an application version upgrade.
- Establish encrypted, versioned backups and test disaster recovery procedures.
- Integrate endpoint monitoring and security telemetry using Wazuh.

## Hardware and Technology Stack

| Component | Specification / purpose |
|---|---|
| CPU | AMD Ryzen 5 3400G |
| Memory | 16 GB RAM |
| Motherboard | Gigabyte B450M DS3H |
| GPU | NVIDIA GeForce RTX 3060 |
| System storage | 1 TB NVMe SSD — Ubuntu and application infrastructure |
| Data storage | 2 TB Fanxiang S101 SATA SSD — dedicated Nextcloud data |
| Operating system | Ubuntu Desktop 26.04.1 LTS |
| Networking | Wi-Fi, DHCP reservation, UFW, iptables and ip6tables |
| Container platform | Docker Engine 29.10.2 and Docker Compose v5.8.1 |
| Cloud services to migrate | Nextcloud 35.0.2, MariaDB 11, Redis 7, Caddy 2 |
| Remote administration | OpenSSH with ED25519 keys; existing Windows administration workstation |
| Backup and monitoring | Restic over SFTP and Wazuh (planned) |

## Target Architecture

```mermaid
flowchart TD
    Internet[Internet] -->|HTTPS - planned| Router[Home router]
    Remote[Remote administrator] -->|Existing remote access| Admin[Windows administration workstation]
    Admin -->|SSH - ED25519| Host[Bare-metal Ubuntu server]
    Router -.->|TCP 80 / 443 - planned cutover| Caddy[Caddy reverse proxy]
    subgraph Cloud[Target Docker deployment on Ubuntu]
        Caddy --> NC[Nextcloud Apache]
        NC --> DB[MariaDB]
        NC --> Redis[Redis]
    end
    Host --- Cloud
    NC --> SSD[2 TB dedicated data SSD]
    DB --> NVMe[1 TB system NVMe]
    Host -.->|Encrypted SFTP backup - planned| Daily[Windows daily backup repository]
    Daily -.->|Independent weekly copy - planned| Offline[Removable offline backup]
```

The diagram represents the intended final deployment, not the current production state. MariaDB and Redis will remain internal to Docker networking. Only Caddy's web ports are intended for public exposure after cutover. SSH remains restricted to the local network.

## Hardware Validation

Before deployment, the hardware was tested to identify infrastructure risks before storing production data.

| Test | Observed result |
|---|---|
| Windows Memory Diagnostic | No errors detected |
| OCCT CPU + RAM, 60 minutes | No errors detected; maximum CPU temperature 65°C |
| OCCT GPU 3D, 30 minutes | No errors detected; approximately 74°C near the end of the test |
| OCCT memory, 30 minutes | No errors detected |
| 2 TB SATA SSD extended SMART self-test | Completed without error |
| 1 TB Seagate HDD extended SMART self-test | Read failure with 90% remaining; drive excluded from deployment |

The Seagate HDD also experienced write I/O failures and intermittent device communication errors during preparation. It was removed rather than trusted with production data or backups. The passing tests provide a useful baseline, but they do not guarantee future hardware reliability.

## Security Controls Implemented

| Security control | Implementation |
|---|---|
| Strong remote authentication | ED25519 SSH keys; password and keyboard-interactive authentication disabled |
| Privileged access protection | Remote root login disabled; Docker administration retained through sudo |
| Host firewall | UFW default-deny incoming and routed traffic; SSH allowed from the local IPv4 subnet |
| Stable addressing | Router-based DHCP reservation |
| Patch management | Automatic Ubuntu security updates; automatic reboots disabled for controlled maintenance |
| Secure container defaults | Published ports bind to localhost by default on the default bridge and newly created user-defined bridge networks |
| Container firewall | IPv4 and IPv6 DOCKER-USER rules drop new forwarded connections from the Wi-Fi interface into standard Docker bridges |
| Firewall persistence | Systemd startup hook reapplies the container firewall rules when Docker starts |
| Storage protection | Systemd mount dependency and mount-point assertion protect Docker startup against a missing data mount |

## Security Control Validation

Two controlled Nginx tests were performed on TCP port 8080 to verify the container network restrictions.

| Test | Expected result | Observed result |
|---|---|---|
| Default published port binding | Localhost only | `127.0.0.1:8080` |
| Local HTTP request | Successful | `HTTP/1.1 200 OK` |
| Connection from separate LAN workstation | Blocked | `TcpTestSucceeded: False` |
| Explicit LAN-address binding, local HTTP request | Successful | `HTTP/1.1 200 OK` |
| Explicit LAN-address binding, remote TCP connection | Blocked | `TcpTestSucceeded: False` |
| IPv4 firewall DROP counter | Increase after blocked traffic | 5 packets, 260 bytes |
| Firewall rules after Docker restart | Present | Verified |

The IPv4 DROP counter increased from zero during the second test, providing direct evidence that the firewall processed the blocked traffic. Both temporary containers and the temporary test network were removed after validation.

## Backup and Migration Strategy

The existing Nextcloud deployment occupies approximately 118 GiB, including approximately 117 GiB in the Nextcloud data directory. The migration will preserve application configuration, user accounts, database records, and the internal data directory path. A cold migration is planned to maintain consistency between the database and files.

The proposed backup architecture uses encrypted Restic repositories on a separate Windows workstation: daily backups to an internal drive and an independent weekly copy to a removable Toshiba drive that can be disconnected. The existing VM backup will be retained until the new deployment and a test restoration are verified. An off-site copy is not yet implemented.

## Project Roadmap

- [x] Hardware diagnostics and unreliable HDD removal
- [x] Ubuntu installation and baseline configuration
- [x] Dedicated ext4 storage and persistent mounting
- [x] DHCP reservation and SSH key authentication
- [x] SSH hardening and UFW configuration
- [x] Automatic security updates and controlled reboot configuration
- [x] Docker Engine and Docker Compose installation
- [x] Docker storage dependency and secure default port binding
- [x] Persistent Docker firewall configuration and IPv4 traffic validation
- [ ] IPv6 traffic validation, full reboot verification, and storage failure simulation
- [ ] BIOS power recovery configuration
- [ ] Backup infrastructure and verified pre-migration backup
- [ ] Cold migration of Nextcloud, MariaDB, Redis configuration, and Caddy
- [ ] Caddy firewall exceptions, router cutover, and external access validation
- [ ] Automated encrypted backups and disaster recovery testing
- [ ] Wazuh integration and security monitoring

## Security Limitations and Risk Management

Defense in depth reduces risk but does not eliminate it. The server and administration workstation currently share a LAN without dedicated VLAN segmentation. A compromised authorized workstation could misuse active SSH sessions or available credentials. The Docker forwarding restrictions are specific to the current Wi-Fi interface and standard bridge networks. IPv6 traffic blocking, full reboot persistence, and failure behavior still require additional testing. Once Nextcloud is exposed publicly, application-level vulnerabilities remain a potential risk.

No credentials, private keys, `.env` files, database dumps, device serial numbers, public addresses, or sensitive production configuration will be published. Evidence and configuration examples will be sanitized before inclusion in this repository.

## Skills Demonstrated

Linux system administration · Infrastructure deployment · Hardware diagnostics · Docker and container networking · SSH hardening · Firewall administration · Security control validation · Vulnerability management · Risk identification · Technical documentation

## Author

**Oscar Lopez Bolanos**

Personal cybersecurity and infrastructure engineering portfolio project focused on secure deployment, practical troubleshooting, and evidence-based security validation.
