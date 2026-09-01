# New Device Onboarding

A repeatable method for adding a new computer, Raspberry Pi, or phone to a private Tailscale + OpenSSH workshop.

## 1. Name the device

Record:

- hostname
- operating system
- local username
- intended role
- Tailscale / MagicDNS name
- SSH public-key fingerprint
- whether the device is an SSH client, server, or both

Use short, unique, stable names.

## 2. Join Tailscale

Install Tailscale and sign into the same tailnet.

Verify:

```bash
tailscale status
tailscale ip -4
```

From another trusted machine:

```bash
tailscale ping <machine-name>
```

Prefer MagicDNS names for daily use. Keep raw private IPs for diagnostics only.

## 3. Decide SSH direction

Ask separately:

- Should the new device SSH **into** other devices?
- Should other devices SSH **into** the new device?

A device can be client-only, server-only, or both.

## 4. Create or verify a unique ED25519 key

On macOS, Linux, Raspberry Pi, or Termux:

```bash
ls -la ~/.ssh
ssh-keygen -lf ~/.ssh/id_ed25519.pub
```

If needed:

```bash
ssh-keygen -t ed25519 -C "<device-name>"
```

On Windows, keys normally live under:

```text
C:\Users\<user>\.ssh\
```

Verify the pair without printing the private key:

```powershell
ssh-keygen -y -f C:\Users\<user>\.ssh\id_ed25519
ssh-keygen -lf C:\Users\<user>\.ssh\id_ed25519.pub
```

**Private key stays on the source device. Public key may be installed on destinations.**

## 5. Enable an SSH server only where needed

Linux / Pi:

```bash
systemctl status ssh
ss -ltnp | grep ':22'
```

Windows PowerShell:

```powershell
Get-Service sshd
Get-NetTCPConnection -LocalPort 22 -State Listen
```

Keep firewalls enabled. Do not expose SSH publicly merely for convenience.

## 6. Install the source device's public key

On Linux/macOS destinations, the usual file is:

```text
~/.ssh/authorized_keys
```

Typical secure state:

- `~/.ssh` mode `700`
- `authorized_keys` mode `600`
- both owned by the login user

Useful checks:

```bash
namei -l ~/.ssh/authorized_keys
stat -c '%A %a %U:%G %n' ~ ~/.ssh ~/.ssh/authorized_keys
```

Append new public keys without deleting unrelated keys.

### Windows administrator accounts

If the Windows destination user belongs to local **Administrators**, OpenSSH may use:

```text
C:\ProgramData\ssh\administrators_authorized_keys
```

instead of the per-user file.

Inspect the effective `sshd_config` before assuming which path applies. Windows also uses ACLs rather than Unix `chmod` semantics.

## 7. Test the raw connection first

Before aliases, prove the explicit connection:

```bash
ssh -vv -o IdentitiesOnly=yes -i ~/.ssh/id_ed25519 <user>@<host>
```

On Windows clients:

```text
ssh -vv -o IdentitiesOnly=yes -i C:\Users\<user>\.ssh\id_ed25519 <user>@<host>
```

Success should include evidence like:

```text
Authenticated ... using "publickey"
```

Then verify:

```bash
whoami
hostname
```

## 8. Add friendly aliases

On Unix-like clients, edit `~/.ssh/config`:

```ssh
Host beta8
    HostName beta8
    User <user>
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
```

On Windows, use:

```text
C:\Users\<user>\.ssh\config
```

The same OpenSSH `Host` block syntax applies.

The completion gate is a plain command such as:

```bash
ssh beta8
```

## 9. Verify the intended mesh

Track each edge explicitly:

| Source | Destination | Command | Auth | Result |
|---|---|---|---|---|
| Mac | Windows host | `ssh <alias>` | publickey | PASS / FAIL |
| Pi | Windows host | `ssh <alias>` | publickey | PASS / FAIL |
| Phone | Windows host | `ssh <alias>` | publickey | PASS / FAIL |
| Windows host | Pi | `ssh <alias>` | publickey | PASS / FAIL |
| Windows host | Mac | `ssh <alias>` | publickey | PASS / FAIL |

A connection is not finished until the friendly alias works reliably.

## 10. When it fails, debug in layers

1. **Identity** — right machine and username?
2. **Tailscale** — peer online and reachable?
3. **Host verification** — host-key issue or authentication issue?
4. **Client key selection** — is the intended key actually offered?
5. **Server authorization** — correct authorized-key file, ownership, ACLs, permissions, `Match` blocks?
6. **Server logs** — capture one failed login.
7. **Agent** — only investigate when key selection truly depends on it.

If the client says `Offering public key` and the server rejects it immediately, server authorization is the next place to look.

## 11. Record the onboarding

Use the template in `templates/device-onboarding-record.md`.

## 12. Offboarding

When a device is retired, lost, or compromised:

1. remove or disable it in Tailscale;
2. identify its public-key fingerprint;
3. remove only that key from destinations it could access;
4. preserve unrelated keys;
5. remove obsolete aliases if useful;
6. update the inventory;
7. verify remaining devices still connect.

This is why every source device gets its own keypair.
