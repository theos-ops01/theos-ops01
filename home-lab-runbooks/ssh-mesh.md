# SSH Mesh

Use ordinary OpenSSH over a private Tailscale network and hide connection details behind SSH aliases.

## Desired user experience

```text
Phone ───┐
Mac ─────┼── ssh beta8 ──► Windows host
Pi ──────┘

Windows ─── ssh pi  ─────► Raspberry Pi
Windows ─── ssh mac ─────► Mac
```

## Alias pattern

Unix-like client (`~/.ssh/config`):

```ssh
Host beta8
    HostName beta8
    User <user>
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes

Host pi
    HostName theospi
    User <user>
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
```

Windows client (`C:\Users\<user>\.ssh\config`): same OpenSSH syntax.

## Verification

For each edge, first test explicitly with `-vv` and `IdentitiesOnly=yes`. Confirm public-key authentication, then test the bare alias.

Useful client evidence:

```text
Offering public key: ...
Server accepts key: ...
Authenticated ... using "publickey".
```

If a key is offered but rejected before a signature challenge, move server-side: authorized-key path, exact key, permissions/ACLs, effective sshd configuration, and logs.

## Host keys

Host-key verification and user authentication are separate layers. Do not globally disable host-key checking to fix authentication.

When changing from an IP alias to a MagicDNS hostname, verify that the host key presented by the name matches the already trusted machine before recording it.

## Safe maintenance rules

- Keep one known-good administrative connection open when changing sshd configuration.
- Validate configuration before reload/restart.
- Prefer reload over restart when sufficient.
- Never delete unrelated authorized keys.
- Never copy private keys between machines just to make the mesh easier.
- Never expose SSH publicly as a shortcut around private-network debugging.
