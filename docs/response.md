# Read the response

Check the HTTP status and `success` before reading the label. Every response is JSON with the same top-level fields.

<p class="fl-partial-note"><span class="fl-badge fl-badge--partial">Partial</span><span>The examples below show selected fields with illustrative values. Real responses also include a <code>details</code> object, described under <a href="#capture-details">capture details</a>.</span></p>

## Decision returned

<div class="fl-annotated" markdown>

```json
{
  "api_version": "3.0",
  "request_id": "9f1c2e7a4b6d4e0f8a3b5c7d9e1f2a4b",
  "success": true,
  "liveness": {
    "label": "live",
    "score": 98.2
  },
  "error": null
}
```

<ol class="fl-legend">
<li><code>api_version</code> is the contract version, always <code>"3.0"</code>.</li>
<li><code>request_id</code> identifies this request. Log it for support.</li>
<li><code>success</code> is <code>true</code> when a decision was produced.</li>
<li><code>liveness.label</code> is the decision: <code>live</code> or <code>spoof</code>. Use it to branch.</li>
<li><code>liveness.score</code> runs from 0 to 100. Higher values indicate stronger live evidence. Use the label for decisions.</li>
<li><code>error</code> is <code>null</code> when <code>success</code> is <code>true</code>.</li>
</ol>

</div>

A `spoof` decision has the same shape with `"label": "spoof"` and is also HTTP 200.

## No decision

<div class="fl-annotated" markdown>

```json
{
  "api_version": "3.0",
  "request_id": "9f1c2e7a4b6d4e0f8a3b5c7d9e1f2a4b",
  "success": false,
  "liveness": null,
  "error": {
    "code": "NO_FACE_DETECTED",
    "message": "No face was detected in the image.",
    "action": "Capture an image with one clearly visible face.",
    "details": {"faces_detected": 0}
  }
}
```

<ol class="fl-legend">
<li><code>success</code> is <code>false</code> and <code>liveness</code> is <code>null</code>.</li>
<li><code>error.code</code> is the value to branch on.</li>
<li><code>error.message</code> describes the problem for logs.</li>
<li><code>error.action</code> is a recovery step you can show or map to your own text.</li>
<li><code>error.details</code> holds extra data for some codes. It may be empty.</li>
</ol>

</div>

## Capture details

Treat every section under `details` as optional and allow `null` values.

| Field | Use it to |
|---|---|
| `details.face_detection.count` | See how many faces were found |
| `details.face_detection` boxes | Locate faces in the image |
| `details.quality` | Explain capture problems. When head pose is present, use it to [guide alignment](capture.md). |
| `details.attributes` | Read [optional age and gender estimates](attributes.md) |

<div class="fl-next" markdown>
[Handle each outcome](results.md)
[Look up an error](errors.md)
</div>
