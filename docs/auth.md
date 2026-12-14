# Authentication

Send the API key generated during startup in the `X-API-Key` header of every verification and readiness request.

```http
X-API-Key: <your-api-key>
```

| Endpoint | API key |
|---|---|
| `POST /verify_liveness` | <span class="fl-badge fl-badge--required">Required</span> |
| `GET /ready` | <span class="fl-badge fl-badge--required">Required</span> |
| `GET /health`, `GET /live` | <span class="fl-badge fl-badge--optional">Not used</span> |

## Load the key locally

For the shell examples, run this on the service host. If you selected a custom state directory, adjust the path.

```bash
export FL_API_KEY="$(cat "$HOME/face-liveness-evaluation/api-key.txt")"
```

For an application, inject `FL_API_KEY` through your backend's secret manager. It is an example client variable, not a service setting.

!!! danger "Keep the key on your backend"
    Keep API keys out of URLs, browser scripts, mobile apps and logs.

## Authentication errors

| HTTP | Meaning | Action |
|---|---|---|
| 401 | Missing or wrong key | Check the header name and the current installation's key. |
| 403 | Option not permitted | Remove the restricted request option. |

[Test the key with readiness](health.md).
