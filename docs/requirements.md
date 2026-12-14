# System requirements

Use the Linux host where you intend to run the service. Put every <span class="fl-badge fl-badge--required">Required</span> item in place before installing. For a <span class="fl-badge fl-badge--recommended">Recommended</span> item, the installer warns but does not stop.

## Host

| Item | Status | What to check |
|---|---|---|
| Processor | <span class="fl-badge fl-badge--required">Required</span> | Linux amd64 (x86-64) with AVX2 visible inside the host or VM. No GPU is needed. |
| Docker | <span class="fl-badge fl-badge--required">Required</span> | Docker Engine with Docker Compose v2 (`docker compose`) |
| Tools | <span class="fl-badge fl-badge--required">Required</span> | Bash, tar and cURL |
| Access | <span class="fl-badge fl-badge--required">Required</span> | A user who can run Docker and write to a persistent home directory |
| Identity | <span class="fl-badge fl-badge--required">Required</span> | A present and stable `/etc/machine-id`. The license is bound to this machine. |
| Port | <span class="fl-badge fl-badge--required">Required</span> | Local port 18081 free, or [choose another port](settings.md) at startup |
| CPU capacity | <span class="fl-badge fl-badge--recommended">Recommended</span> | 8 vCPU. See [sizing](#recommended-sizing). |
| Memory | <span class="fl-badge fl-badge--recommended">Recommended</span> | 16 GB of host RAM |
| Disk | <span class="fl-badge fl-badge--recommended">Recommended</span> | 100 GB disk capacity |
| Clock | <span class="fl-badge fl-badge--recommended">Recommended</span> | A synchronized system clock. License validity is checked against it. |

## Recommended sizing

For an evaluation host, plan for **8 vCPU, 16 GB RAM and 100 GB disk capacity**. These are sizing recommendations, not enforced minimums. A smaller host may produce a warning but is not blocked.

The service container itself is limited to **10g** of memory by default, and Docker enforces that limit. [Change it with `--memory`](settings.md) if your host needs a different value.

## Check the host

```bash
uname -sm
nproc
grep -qw avx2 /proc/cpuinfo && echo "AVX2 available"
free -h
df -h "$HOME"
docker info
docker compose version
curl --version
test -s /etc/machine-id && echo "Machine ID present"
```

Expect `Linux x86_64`, both confirmation messages and no errors from Docker. Resolve any missing item before [installing and activating the package](install.md).
