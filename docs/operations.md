# Manage the service

Run these commands from the extracted package directory with the same account used for installation.

| Command | Effect |
|---|---|
| `./install.sh status` | Show container state, health, readiness and license expiry |
| `./install.sh logs` | Show the last 200 service log lines |
| `./install.sh stop` | Stop the service and keep the installation state |
| `./install.sh restart` | Start again with saved settings and run startup checks |
| `./install.sh backup` | Save the installation state to an owner-only archive |

## Restart safely

1. Pause incoming requests.
2. Run `./install.sh restart`.
3. Wait for [readiness](health.md) before resuming traffic.

## Preserve state

Keep the package directory and the state directory under `$HOME/face-liveness-evaluation`. Run a backup before maintenance.

```bash
./install.sh backup
```

!!! warning "Protect the backup"
    The archive contains installation secrets. Restrict access to it as you would to the API key. A backup does not authorize a different machine.

<div class="fl-next" markdown>
[Renew a license](license.md)
[Troubleshooting](help.md)
</div>
