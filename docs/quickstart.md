# First request

After [activation and startup](install.md), open a Bash shell on the host. Use a consented test photo named `face.jpg` in your current directory.

<div class="fl-steps" markdown>
<div class="fl-step" markdown>

## Load the API key

```bash
export FL_API_KEY="$(cat "$HOME/face-liveness-evaluation/api-key.txt")"
```

</div>
<div class="fl-step" markdown>

## Check readiness

```bash
curl -sS -H "X-API-Key: $FL_API_KEY" http://127.0.0.1:18081/ready
```

Continue when both `ready` and `engine_loaded` are `true`. If they are not, [check the service](help.md).

</div>
<div class="fl-step" markdown>

## Send the photo

```bash
curl -sS -H "X-API-Key: $FL_API_KEY" \
  -F 'file=@face.jpg' http://127.0.0.1:18081/verify_liveness
```

Read `success` first. If it is `true`, `liveness.label` is `live` or `spoof`. Otherwise follow `error.action`. [Compare sample responses](response.md).

</div>
<div class="fl-step" markdown>

## Clear the key

```bash
unset FL_API_KEY
```

</div>
</div>
