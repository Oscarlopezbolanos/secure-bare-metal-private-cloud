
# 05 — SSH Hardening

[← Project overview](../README.md) · [Previous: Network configuration](04-network-configuration.md)

**Status:** SSH key authentication and server-side authentication restrictions configured and validated.

## Objective

Secure remote administration of the Ubuntu server by replacing password-based SSH authentication with ED25519 keys, disabling direct root login and restricting access to the local network.

## Implementation

I installed and enabled OpenSSH Server, then verified that the service was running:

```bash
sudo apt install openssh-server
sudo systemctl enable --now ssh
sudo systemctl status ssh
```

I configured separate ED25519 key pairs for three client environments: the Windows desktop, the Windows laptop and the Kali Linux laptop. I retained the existing desktop SSH key and created a dedicated key for this server instead of overwriting it.

Example key generation and public-key deployment from Kali Linux:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/homelab_ed25519
ssh-copy-id -i ~/.ssh/homelab_ed25519.pub <user>@<server-ip>
```

Private keys remain on their respective clients. The public keys are stored in the server account's `~/.ssh/authorized_keys` file. Key passphrases protect private keys at rest and are distinct from the server account password.

I also configured an SSH client alias (`~/.ssh/config`) to simplify administration:

```sshconfig
Host homelab
    HostName <server-ip>
    User <user>
    IdentityFile ~/.ssh/homelab_ed25519
    IdentitiesOnly yes
    PreferredAuthentications publickey
```

After establishing key-based access from all three environments, I disabled password-based SSH authentication using `/etc/ssh/sshd_config.d/00-hardening.conf`:

```text
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
```

The host firewall also restricts TCP port 22 to the local IPv4 subnet. The server account password remains available for local authentication and `sudo`.

## Validation and Troubleshooting

An initial misspelling of `KbdInteractiveAuthentication` caused the configuration validation to fail. I corrected the file, validated its syntax and reloaded SSH:

```bash
sudo sshd -t
sudo sshd -T | grep -E 'passwordauthentication|pubkeyauthentication|permitrootlogin|kbdinteractiveauthentication'
sudo systemctl reload ssh
```

| Test | Observed result |
|---|---|
| Key-based access from three client environments | Successful before password authentication was disabled |
| SSH configuration syntax | Passed after correction |
| Public-key authentication | Enabled |
| Password and keyboard-interactive authentication | Disabled |
| Direct root login | Disabled in effective configuration |
| Connection without public-key authentication | `Permission denied (publickey).` |

The negative authentication test confirmed that the server advertised only public-key authentication. Independent root-login testing and post-hardening reconnection from each client were not separately documented.

## Security Considerations

These controls reduce exposure to password brute-force attacks, password spraying and unauthorized remote administration. They do not protect against misuse of an unlocked private key, an active SSH session or a compromised authorized workstation.

Actual usernames, IP addresses, key fingerprints and key material are omitted from this public documentation. SSH is not intended to be forwarded directly to the internet.

**Security principles:** Least privilege, strong authentication, attack surface reduction and defense in depth.

[Next: Host firewall](06-host-firewall.md)
