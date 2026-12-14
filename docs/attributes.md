# Age and gender

Age and gender estimation are independent optional features. Both start disabled. Enable only the estimates your application needs and is permitted to use.

!!! note "Estimates only"
    Estimates cannot establish verified age or identity. Allow missing or `null` values under `details.attributes`.

## Enable age only

Run from the installed package directory. Restarting interrupts traffic briefly.

```bash
FL_ENABLE_AGE=true FL_ENABLE_GENDER=false ./install.sh restart
```

The setting is saved and kept across later restarts. You can also set it at first start. See [environment variables](environment.md).

## Choose per request

Use `include_age` and `include_gender` independently.

| Query value | Feature enabled | Feature disabled |
|---|---|---|
| Omitted | Include the estimate | Skip |
| `false` | Skip | Skip |
| `true` | Include the estimate | Feature unavailable |

[Load your API key](auth.md), then try the age-only configuration.

```bash
curl -sS -H "X-API-Key: $FL_API_KEY" -F 'file=@face.jpg' \
  'http://127.0.0.1:18081/verify_liveness?include_age=true&include_gender=false'
```

## Restore defaults

```bash
FL_ENABLE_AGE=false FL_ENABLE_GENDER=false ./install.sh restart
```
