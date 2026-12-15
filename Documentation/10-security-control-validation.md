
# 10 — Security Control Validation

[← Project overview](../README.md) · [Previous: Docker installation and security](08-09-docker-installation-and-security.md)

**Status:** Preproduction IPv4 container isolation tests passed; additional resilience and exposure testing pending.

## Objective

Validate the security controls implemented on the bare-metal Ubuntu server before migrating Nextcloud. I used positive and negative tests to distinguish a working service from a service that is intentionally inaccessible over the network.

## 1. Authentication and Host Baseline

| Control | Observed result |
|---|---|
| ED25519 SSH authentication | Successful from three client environments before password authentication was disabled |
| SSH without public-key authentication | `Permission denied (publickey).` |
| SSH root login | Disabled in effective configuration |
| UFW | Active; default deny incoming and routed traffic |
| Docker storage dependency | `/srv/nextcloud-data` loaded as a required mount |
| Automatic security updates | APT timers and periodic settings verified |

These checks establish a configuration baseline; not every control was independently tested under failure conditions.

## 2. Test A — Default Localhost Port Binding

I created a temporary bridge network and deployed Nginx without explicitly specifying a host IP address.

```bash
sudo docker network create security-test
sudo docker run -d --name security-test --network security-test -p 8080:80 nginx:alpine
sudo docker ps
curl -I http://127.0.0.1:8080
```

From a separate Windows workstation, I tested the server's LAN address (replace `SERVER_LAN_IP` with the actual address):

```powershell
Test-NetConnection SERVER_LAN_IP -Port 8080
```

| Test | Expected | Observed |
|---|---|---|
| Published port | Localhost only | `127.0.0.1:8080->80/tcp` |
| Local HTTP request | Success | HTTP 200 OK |
| Remote TCP connection | Failure | `TcpTestSucceeded: False` |
| Host reachability | Reachable | `PingSucceeded: True` |

**Result:** Passed. The container was functional without being accessible from the test workstation.

```bash
sudo docker rm -f security-test
sudo docker network rm security-test
```

## 3. Test B — Defense Against Explicit Port Exposure

After restarting Docker, I confirmed that IPv4 and IPv6 `DOCKER-USER` rules were present and the systemd `ExecStartPost` firewall hook was loaded. I then explicitly published a temporary container on the server's LAN address, overriding the localhost default.

```bash
# Replace SERVER_LAN_IP before executing.
sudo docker run -d --name firewall-test -p SERVER_LAN_IP:8080:80 nginx:alpine
curl -I http://SERVER_LAN_IP:8080
sudo iptables -L DOCKER-USER -n -v
```

I repeated the Windows connectivity test from Test A and inspected the IPv4 firewall counters again.

| Verification | Observed result |
|---|---|
| Local HTTP request | HTTP 200 OK |
| Remote TCP connection | Failed; host remained reachable |
| `wlp6s0` → `docker0` DROP counter | Increased from 0 to 5 packets (260 bytes) |

**Result:** Passed. The counter increase corroborated that the forwarding firewall blocked new inbound traffic despite explicit port publication.

```bash
sudo docker rm -f firewall-test
```

## 4. Evidence and Limitations

Suggested screenshot filenames (screenshots not embedded):

- `localhost-binding-and-http.png`
- `localhost-remote-connection-denied.png`
- `firewall-rules-and-local-http.png`
- `explicit-binding-remote-connection-denied.png`
- `firewall-drop-counters.png`

The tests demonstrate IPv4 isolation on the current Wi-Fi interface, not complete LAN segmentation. IPv6 traffic blocking, full reboot persistence, actual SSD mount failure, and public HTTPS exposure remain untested. Compromise of an authorized SSH client remains a risk.

Before production cutover, verify backups and restore capability, configure explicit Caddy web-port exceptions, and test the intended exposure. Keep the original VM available for rollback.

**Security principles:** Defense in depth, least privilege, secure defaults, attack surface reduction and evidence-based validation.

[Next: Nextcloud migration](11-nextcloud-migration.md) (planned)
