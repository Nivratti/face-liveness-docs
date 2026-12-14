# Verify liveness

<div class="fl-endpoint">
<span class="fl-method fl-method--post">POST</span>
<span class="fl-endpoint__path">/verify_liveness</span>
<span class="fl-endpoint__meta"><span class="fl-badge fl-badge--required">API key</span><span class="fl-badge fl-badge--optional">multipart/form-data</span></span>
<p class="fl-endpoint__desc">Checks one selfie and returns a liveness decision or an error.</p>
</div>

## Request

Send `multipart/form-data` with exactly one part named `file`. Attach the image as a file with a filename, and let your HTTP client set the multipart boundary. Put options in the URL query string. [Authenticate](auth.md) with the `X-API-Key` header.

```bash
curl -sS -H "X-API-Key: $FL_API_KEY" -F 'file=@face.jpg' \
  'http://127.0.0.1:18081/verify_liveness?include_age=false&include_gender=false'
```

## Image requirements

| Item | Requirement |
|---|---|
| Formats | JPEG (recommended), PNG, WebP and BMP |
| Not supported | GIF, TIFF and animated or multi-frame images |
| File size | Up to 20 MiB per upload by default. Your deployment may set a lower limit. |
| Dimensions | Very large images are rejected. The error details report the limits. |
| Content | One clearly visible face. See [capture guidance](capture.md). |

The service identifies the format from the file content, not the filename. A rejected format returns HTTP 415 with `supported_types` in `error.details`.

## Query parameters

All parameters are optional. Use each at most once.

| Name | Value | When omitted |
|---|---|---|
| `include_age` | `true` or `false` | Use the deployment setting |
| `include_gender` | `true` or `false` | Use the deployment setting |
| `profile` | A verification profile supplied by your vendor | Use the configured default |
| `pipeline` | A processing option supplied by your vendor | Use the configured default |

Leave `profile` and `pipeline` unset unless your vendor gives you specific values. [Configure estimates](attributes.md) before requesting age or gender.

## Responses

| HTTP | Meaning |
|---|---|
| 200 | A decision was produced. Read `liveness.label`. |
| 4xx, 5xx | No decision. Read `error.code` and `error.action`. |

<div class="fl-next" markdown>
[Read the response](response.md)
[Look up an error](errors.md)
[Browse code examples](examples.md)
</div>
