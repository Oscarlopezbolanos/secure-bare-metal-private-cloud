
# 08–09 — Docker Installation and Security Hardening

[← Project overview](../README.md) · [Previous: Patch management](07-patch-management.md)

**Status:** Docker installed; storage and network hardening configured; IPv4 isolation tests passed. Production exposure and full reboot validation remain pending.

## Objective

Deploy a container platform for Nextcloud, MariaDB, Redis and Caddy, with security controls in place before migrating production data or exposing services.

## 08 — Docker Installation

I installed Docker Engine from Docker's signed APT repository on Ubuntu 26.04.1 LTS, rather than installing Docker Desktop. The repository signing key was stored at `/etc/apt/keyrings/docker.asc`.

The final `/etc/apt/sources.list.d/docker.sources` configuration was:

```text
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: resolute
Components: stable
Architectures: amd64
Signed-By: /etc/apt/keyrings/docker.asc
```

The initial configuration failed because the `Components` field was missing. A subsequent attempt left a literal shell expression in the `Suites` field, causing HTTP 404 errors. Correcting the repository file resolved both issues.

```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
sudo docker run --rm hello-world
```

| Component | Observed result |
|---|---|
| Docker Engine | 29.10.2 |
| Docker Compose | v5.8.1 |
| Docker service | Active and enabled |
| Test container | Successfully executed |

Docker administration uses `sudo` rather than granting routine access through the root-equivalent `docker` group.

## 09 — Docker Security Hardening

### Storage protection

The following systemd drop-in ties Docker startup to the dedicated Nextcloud SSD:

`/etc/systemd/system/docker.service.d/storage-protection.conf`

```ini
[Unit]
RequiresMountsFor=/srv/nextcloud-data
AssertPathIsMountPoint=/srv/nextcloud-data
```

This reduces the risk of starting Docker against an unmounted data directory. The dependency was confirmed through `systemctl show`. See [Storage configuration](03-storage-configuration.md) for details.

### Secure default port binding

Because Docker-published ports can bypass ordinary UFW incoming rules, I configured new bridge networks and the default bridge to bind published ports to localhost by default.

`/etc/docker/daemon.json`

```json
{
  "ip": "127.0.0.1",
  "default-network-opts": {
    "bridge": {
      "com.docker.network.bridge.host_binding_ipv4": "127.0.0.1"
    }
  }
}
```

An initial JSON syntax error was corrected before restarting Docker. The daemon configuration was validated successfully:

```bash
sudo dockerd --validate --config-file=/etc/docker/daemon.json
sudo systemctl restart docker
```

### Persistent container firewall

I added a second layer of protection using the IPv4 and IPv6 `DOCKER-USER` chains. The rules drop new forwarded connections from the current Wi-Fi interface into standard Docker bridges, including explicitly published ports on those paths.

`/usr/local/sbin/docker-firewall.sh`

```bash
#!/bin/bash
set -e

for fw in iptables ip6tables; do
    for bridge in docker0 br+; do
        "$fw" -w -C DOCKER-USER -i wlp6s0 -o "$bridge" -m conntrack --ctstate NEW -j DROP ||
        "$fw" -w -I DOCKER-USER 1 -i wlp6s0 -o "$bridge" -m conntrack --ctstate NEW -j DROP
    done
done
```

The script checks each rule before inserting it, avoiding duplicate rules. Initial `Bad rule` messages came from checking rules that did not yet exist; subsequent inspection confirmed successful insertion.

A systemd startup hook reapplies these rules when Docker starts:

`/etc/systemd/system/docker.service.d/firewall.conf`

```ini
[Service]
ExecStartPost=/usr/local/sbin/docker-firewall.sh
```

After setting script permissions to `750`, I validated its syntax, reloaded systemd and restarted Docker. Both chains and the startup hook were verified.

## Validation Summary

| Test | Observed result |
|---|---|
| Default published port on a new bridge | `127.0.0.1:8080` |
| Local Nginx connection | HTTP 200 OK |
| Remote connection from Windows | Denied |
| Explicit IPv4 LAN port publication | Local access successful; remote access denied |
| IPv4 DROP counter | 5 packets, 260 bytes |
| Rules after Docker restart | Present in both chains |
| Temporary test containers | Removed |

Detailed test procedures and evidence are reserved for [Security control validation](10-security-control-validation.md).

## Security Considerations and Limitations

The localhost binding is a default, not an absolute restriction. The forwarding rules are interface- and bridge-specific and do not cover every Docker networking mode or host-level listener. Changing to Ethernet requires reviewing the rules. IPv6 rules were inspected, but IPv6 traffic blocking, full reboot persistence and simulated SSD mount failure have not been tested.

Only Caddy's intended web ports will be published for production after explicit firewall exceptions and exposure testing. MariaDB and Redis will remain internal. Nextcloud migration is pending.

**Security principles:** Defense in depth, least privilege, secure defaults, attack surface reduction and evidence-based validation.

[Next: Security control validation](10-security-control-validation.md)
