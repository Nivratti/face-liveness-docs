# License renewal

Request a renewal from your vendor before the current license expires. `./install.sh status` shows the expiry date. Keep the original host, account, package and state directory, and plan for a brief service interruption.

<div class="fl-steps" markdown>
<div class="fl-step" markdown>

## Save the new license

Save the replacement license as `renewed-license.json` in the package directory.

</div>
<div class="fl-step" markdown>

## Apply it and check the service

```bash
./install.sh renew --license renewed-license.json
./install.sh status
```

Confirm [readiness](health.md) with your existing API key. Renewal keeps the installation identity and the API key.

</div>
</div>

!!! warning "Changing hosts"
    Contact your vendor before rebuilding or moving the host. If a license does not match, keep the existing state and check the host clock and the license file. Do not delete the installation or regenerate its identity.
