# Error codes

Branch on `error.code` when the API returns JSON. Treat a missing or unreadable response as an unresolved request.

!!! danger "Never grant access on an error"
    An error means no decision was made. Do not treat it as `live`.

<div class="fl-outcomes">
<div class="fl-outcome fl-outcome--spoof"><div class="fl-outcome__title">Fix the request</div><span class="fl-outcome__meta">400 · 401 · 403 · 413 · 415</span><p>The request, key or file needs to change. Do not retry unchanged.</p></div>
<div class="fl-outcome fl-outcome--error"><div class="fl-outcome__title">Retake the selfie</div><span class="fl-outcome__meta">422</span><p>The image could not be used. Ask for a new capture.</p></div>
<div class="fl-outcome fl-outcome--info"><div class="fl-outcome__title">Retry later</div><span class="fl-outcome__meta">503 · 500</span><p>The service could not finish. Retry with a bounded delay.</p></div>
</div>

## Fix the request

| HTTP | Codes | Recovery |
|---|---|---|
| 400 | `EMPTY_BODY`, `FILE_REQUIRED`, `EMPTY_FILE`, `INVALID_REQUEST` | Send one nonempty file in the `file` part and check [parameter spelling](verify.md#query-parameters). |
| 400 | `UNKNOWN_PIPELINE`, `UNKNOWN_PROFILE` | Remove the override or use a value supplied by your vendor. |
| 401 | `AUTHENTICATION_REQUIRED`, `INVALID_CREDENTIALS` | Check the [API key](auth.md). |
| 403 | `ACCESS_DENIED`, `TEST_OVERRIDE_NOT_ALLOWED` | Remove restricted options. |
| 413 | `FILE_TOO_LARGE`, `REQUEST_TOO_LARGE` | Reduce the upload size. See [image requirements](verify.md#image-requirements). |
| 415 | `UNSUPPORTED_MEDIA_TYPE` | Use multipart encoding and a [supported image format](verify.md#image-requirements). |

## Retake the selfie

| HTTP | Codes | Recovery |
|---|---|---|
| 422 | `INVALID_IMAGE`, `IMAGE_DIMENSIONS_EXCEEDED` | Export a valid, smaller JPEG. |
| 422 | `NO_FACE_DETECTED`, `MULTIPLE_FACES_DETECTED`, `QUALITY_CHECK_FAILED` | [Capture a new selfie](capture.md). |

## Retry later

| HTTP | Codes | Recovery |
|---|---|---|
| 503 | `SERVICE_BUSY`, `QUEUE_TIMEOUT`, `INFERENCE_TIMEOUT` | Reduce concurrency and retry with a bounded delay. Honor `Retry-After` when present. |
| 503 | `SERVICE_NOT_READY`, `AUDIT_UNAVAILABLE` | Pause traffic and check [readiness](health.md) and logs. |
| 500 | `INFERENCE_FAILED`, `INTERNAL_ERROR` | Keep the `request_id` and [contact support](help.md#contact-support) if it repeats. |

An incorrect path or method can produce 404 or 405. Check that your client uses `POST /verify_liveness`.
