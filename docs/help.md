# Troubleshooting

Start in the extracted package directory and collect the current state.

```bash
./install.sh status
./install.sh logs
```

## Installation and startup

| Symptom | Likely cause | Recovery |
|---|---|---|
| Preparation stops | Missing CPU support or Docker access | [Check the requirements](requirements.md) under the installation account. |
| Package check fails | Damaged or incomplete package | Obtain an intact copy from your vendor. Keep the existing state. |
| License rejected | Wrong host, account, file or clock | Check the system clock, original host, account and license file. [Review renewal](license.md). |
| Port in use | Another service uses the port | Choose a free [local port](settings.md) and update the client URL. |

## Requests

| Symptom | Likely cause | Recovery |
|---|---|---|
| Connection refused | Service stopped, or wrong host | Confirm the service is running. Inside another container, `127.0.0.1` refers to that container. |
| Healthy but not ready | Still starting, or a startup problem | Check [authenticated readiness](health.md) and the startup logs. |
| HTTP 401 | Missing or wrong API key | Check the `X-API-Key` header and the [current key](auth.md). |
| Upload rejected | Request or image problem | Match the [error code](errors.md) to a recovery step. |
| Frequent 422 errors | Capture conditions | Follow the [capture guidance](capture.md). |

!!! tip "Keep the request ID"
    Every response includes `request_id`. Record it with the time so support can trace a single request.

## Contact support

Use the contact that supplied your evaluation package. Include:

- the time, with time zone
- the `request_id`, HTTP status and `error.code`
- a redacted excerpt from `./install.sh logs`

!!! warning "Do not send"
    Selfies, API keys, license files, backups or installation archives.
