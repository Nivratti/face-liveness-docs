# Docker installation

Start on the [target host](requirements.md). Keep the same Linux account and installation directory throughout.

<ol class="fl-flow fl-flow--numbered fl-flow--compact" aria-label="Installation overview">
<li><a href="#extract-the-package"><strong>Extract</strong></a></li>
<li><a href="#prepare-the-installation"><strong>Prepare</strong></a></li>
<li><a href="#send-the-activation-request"><strong>Request</strong></a></li>
<li><a href="#receive-the-signed-license"><strong>License</strong></a></li>
<li><a href="#start-the-service"><strong>Start</strong></a></li>
<li class="fl-flow__accent"><a href="#verify-readiness"><strong>Verify</strong></a></li>
</ol>

<div class="fl-steps" markdown>
<div class="fl-step" markdown>

## Extract the package

Your package arrives as a compressed `.tar.gz` file or an uncompressed `.tar` file. Use the command that matches your file and replace the name with the one supplied to you.

=== "TAR.GZ"

    ```bash
    tar -xzf evaluation.tar.gz
    ```

=== "TAR"

    ```bash
    tar -xf evaluation.tar
    ```

Open the extracted directory that contains `install.sh`. Run every later command from there.

</div>
<div class="fl-step" markdown>

## Prepare the installation

```bash
./install.sh prepare
```

The installer checks the host and the package, then creates persistent state under `$HOME/face-liveness-evaluation`. Resolve any reported error before continuing.

</div>
<div class="fl-step" markdown>

## Send the activation request

Send only `activation-request.json` from the state directory to your vendor, through the agreed channel.

```bash
ls -l "$HOME/face-liveness-evaluation/activation-request.json"
```

!!! warning "Keep installation state private"
    Never send the state directory, installation key, backup or API key. Keep the state intact between preparation and startup.

</div>
<div class="fl-step" markdown>

## Receive the signed license

Your vendor returns a license signed for this installation. Save it as `site-license.json` beside `install.sh`.

</div>
<div class="fl-step" markdown>

## Start the service

```bash
./install.sh start --license site-license.json
```

The installer checks the license, starts the container and runs a startup test. It prints the local address and the API key location. To change the port, CPU, thread or memory defaults, see [resource settings](settings.md).

</div>
<div class="fl-step" markdown>

## Verify readiness

```bash
./install.sh status
```

The status shows the container state, the health response, the [readiness](health.md) response and the license expiry date. Continue when readiness shows `"ready":true`.

</div>
</div>

<div class="fl-next" markdown>
[Send your first request](quickstart.md)
[Manage the service](operations.md)
</div>
