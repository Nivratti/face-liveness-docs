# Resource settings

The service listens on `127.0.0.1:18081` and uses all available CPUs by default. Override a setting when you start the service. Settings persist across restarts.

| Option | Default | Accepted values | What it controls |
|---|---|---|---|
| `--port` | `18081` | A free local port | Host port on `127.0.0.1`. Update your client URL too. |
| `--cpus` | All CPUs | `0.1` up to the host CPU count | Container CPU budget |
| `--threads` | `auto` | `auto` or `1`–`128` | Inference threads. `auto` follows the CPU budget and container limits. |
| `--memory` | `10g` | A size such as `10g` or `12288m` | Container memory limit, enforced by Docker |

!!! tip "Keep threads on automatic"
    Use a fixed thread count only when you need one. Keep it at or below the CPU budget. The installer warns when threads exceed `--cpus`, because extra threads usually slow requests down.

## Set options at first start

For example, on a host with at least four available CPUs:

```bash
./install.sh start --license site-license.json --port 18082 --cpus 4 --memory 10g
```

## Adjust a running installation

A restart briefly interrupts requests.

```bash
./install.sh restart --threads 2
./install.sh restart --threads auto
```

## Environment variables

You can also set CPU, memory and thread values with `FL_CPUS`, `FL_MEMORY_LIMIT` and `FL_SDK_THREADS`. An option overrides its variable. See [environment variables](environment.md) for precedence and examples.
