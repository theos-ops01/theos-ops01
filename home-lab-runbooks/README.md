# Home Lab Runbooks

Small, repeatable operations playbooks for a private Tailscale + OpenSSH workshop.

The goal is **boring infrastructure**: new machines should be easy to join, easy to identify, easy to revoke, and easy to reach with commands such as `ssh pi`, `ssh mac`, or `ssh beta8`.

## Principles

- Tailscale provides private device reachability.
- OpenSSH provides shell authentication.
- SSH config provides human-friendly aliases.
- Each source device owns its own private key.
- Only public keys are distributed to destinations.
- Prefer MagicDNS names over memorized private IP addresses.
- Diagnose from evidence, especially server logs, rather than weakening security.
- Preserve existing access while repairing one connection.

## Runbooks

- [`device-onboarding.md`](device-onboarding.md) — add a computer, Pi, or phone to the workshop.
- [`ssh-mesh.md`](ssh-mesh.md) — build and verify friendly SSH edges between trusted devices.
- [`windows-openssh-notes.md`](windows-openssh-notes.md) — Windows OpenSSH behavior worth remembering.
- [`templates/device-onboarding-record.md`](templates/device-onboarding-record.md) — a reusable device record.

## Security

This repository intentionally contains **no real private keys, passwords, tokens, tailnet names, private IP inventory, host-key fingerprints, or production data**.

Never commit private SSH keys. Treat public-key fingerprints and internal host inventories as potentially sensitive operational metadata too; publish them only intentionally.
