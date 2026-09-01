# Windows OpenSSH Notes

These notes capture the Windows-specific behaviors that most often make a healthy SSH key look broken.

## Administrator accounts use a different authorized-key path

With the stock Windows OpenSSH server configuration, members of the local **Administrators** group may be matched by:

```text
Match Group administrators
    AuthorizedKeysFile __PROGRAMDATA__/ssh/administrators_authorized_keys
```

That means the effective file is typically:

```text
C:\ProgramData\ssh\administrators_authorized_keys
```

and the usual per-user file may be ignored for that account.

Before fixing anything, inspect:

```powershell
Get-Content C:\ProgramData\ssh\sshd_config
```

and confirm the effective behavior for the target user.

## ACLs matter

Windows OpenSSH authorization depends on Windows ACLs, not Unix `chmod` semantics.

For administrator authorized keys, preserve existing state first and apply only the ACLs required by the effective OpenSSH configuration. A common secure pattern grants full control only to local Administrators and SYSTEM and removes inherited permissions, but always inspect current policy before changing it.

Validate configuration after changes:

```powershell
& 'C:\Windows\System32\OpenSSH\sshd.exe' -t
```

## No restart is required for every key change

Adding or removing a line from an authorized-keys file generally does not require rewriting `sshd_config`. Avoid service restarts unless the configuration itself changed or evidence shows they are needed.

## A useful diagnostic sequence

```powershell
Get-Service sshd
Get-NetTCPConnection -LocalPort 22 -State Listen
ssh -vvv <user>@<host>
```

If the client offers the expected key but the server rejects it immediately, investigate the destination authorized-key file and ACLs before enabling agents or generating replacement keys.

## Keep the private path private

A good home-lab pattern is to scope inbound SSH to Tailscale peers rather than all networks. Keep the Windows firewall enabled and inspect the active OpenSSH rule before changing it.

Do not treat Tailscale SSH and ordinary OpenSSH-over-Tailscale as the same feature. You can use ordinary OpenSSH over a Tailscale address or MagicDNS name without enabling Tailscale SSH.
