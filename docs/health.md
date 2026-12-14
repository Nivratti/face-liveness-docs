# Health and readiness

Use readiness to decide when to send traffic. Use health and live checks for process monitoring.

<div class="fl-endpoints">
<div class="fl-endpoint">
<span class="fl-method fl-method--get">GET</span>
<span class="fl-endpoint__path">/ready</span>
<span class="fl-endpoint__meta"><span class="fl-badge fl-badge--required">API key</span></span>
<p class="fl-endpoint__desc">The service can accept verification requests.</p>
</div>
<div class="fl-endpoint">
<span class="fl-method fl-method--get">GET</span>
<span class="fl-endpoint__path">/health</span>
<span class="fl-endpoint__meta"><span class="fl-badge fl-badge--optional">No key</span></span>
<p class="fl-endpoint__desc">The web service responds with <code>status</code> set to <code>ok</code>.</p>
</div>
<div class="fl-endpoint">
<span class="fl-method fl-method--get">GET</span>
<span class="fl-endpoint__path">/live</span>
<span class="fl-endpoint__meta"><span class="fl-badge fl-badge--optional">No key</span></span>
<p class="fl-endpoint__desc">The process responds with <code>live</code> set to <code>true</code>.</p>
</div>
</div>

## Check readiness

[Load the API key](auth.md) first.

```bash
curl -i -H "X-API-Key: $FL_API_KEY" http://127.0.0.1:18081/ready
```

A ready service returns HTTP 200.

```json
{"ready": true, "engine_loaded": true}
```

## When it is not ready

A healthy process may still be starting.

| Response | Action |
|---|---|
| 503 | Pause traffic and check again after a short wait. |
| 401 | Correct the API key. |
| Keeps failing | [Inspect the logs](help.md). |
