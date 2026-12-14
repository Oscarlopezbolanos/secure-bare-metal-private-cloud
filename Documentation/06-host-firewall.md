
# 06 — Host Firewall

[← Project overview](../README.md) · [Previous: SSH hardening](05-ssh-hardening.md)

**Status:** UFW enabled and default policies verified. Local SSH access operational.

## Objective

Reduce the Ubuntu server's network attack surface by denying unsolicited incoming traffic and permitting only the administrative access required during preproduction deployment.

## Implementation

I configured Uncomplicated Firewall (UFW) with a default-deny incoming policy and allowed outbound connections for system updates, image downloads and future backup operations.

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from <LAN-CIDR> to any port 22 proto tcp
sudo ufw enable
sudo ufw status verbose
```

Replace `<LAN-CIDR>` with the actual trusted local IPv4 subnet before executing the SSH allow rule. The rule was added before enabling UFW to avoid interrupting remote administration.

| Traffic | Policy |
|---|---|
| Incoming | Deny by default |
| Outgoing | Allow by default |
| Routed | Deny by default (verified) |
| SSH — TCP 22 | Allow from the local IPv4 subnet |
| HTTP/HTTPS — TCP 80/443 | Not opened through UFW during this phase |
| MariaDB and Redis | No inbound allow rules |
| Logging | Enabled, low verbosity |

SSH access is additionally protected by ED25519 key authentication, disabled password authentication and disabled direct root login.

## Validation

I reviewed the effective firewall policy and established a baseline of listening services:

```bash
sudo ufw status verbose
sudo ss -tulnp
sudo docker ps
```

| Verification | Observed result |
|---|---|
| UFW status | Active and enabled at startup |
| Default policies | Deny incoming, allow outgoing, deny routed |
| Explicit inbound rule | TCP 22 from the local IPv4 subnet |
| Authorized LAN SSH access | Successful |
| Docker API listener | None detected |
| Running containers during baseline assessment | None |

SSH was listening on IPv4 and IPv6 wildcard addresses. Other listeners included local DNS resolution, time synchronization, printing and multicast DNS discovery. A listening socket alone does not establish that a service is remotely reachable.

## Security Considerations and Limitations

This configuration reduces unnecessary network exposure and limits the sources permitted to initiate SSH connections. It does not provide device-level isolation within the permitted subnet or protect against misuse of credentials on a compromised workstation.

Docker-published ports may bypass normal UFW incoming rules. Separate container firewall controls and connectivity tests are documented in [Docker security](09-docker-security.md) and [Security control validation](10-security-control-validation.md).

No independent host-level deny test or external IPv6 connectivity test was documented during this phase. Existing UFW framework rules may permit specific protocol traffic despite the default-deny policy. Public web access and router port forwarding remain pending for the new server.

Actual network addresses are omitted for public documentation.

**Security principles:** Least privilege, default deny, attack surface reduction and defense in depth.

[Next: Patch management](07-patch-management.md)
