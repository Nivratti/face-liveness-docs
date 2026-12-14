# Environment variables

`install.sh` reads a small set of environment variables. Use them to set resources, enable age or gender estimates, or keep the installation in a custom directory. To change the port, use [`--port`](settings.md). There is no port variable.

## Reference

| Variable | Default | Accepted values | Option |
|---|---|---|---|
| `FL_CPUS` | All CPUs | `0.1` up to the host CPU count | `--cpus` |
| `FL_MEMORY_LIMIT` | `10g` | A size such as `10g` or `12288m` | `--memory` |
| `FL_SDK_THREADS` | `auto` | `auto` or `1`–`128` | `--threads` |
| `FL_ENABLE_AGE` | `false` | `true` or `false` | None |
| `FL_ENABLE_GENDER` | `false` | `true` or `false` | None |
| `FL_EVAL_STATE_DIR` | `~/face-liveness-evaluation` | A persistent directory path | `--state-dir` |

All values except `FL_EVAL_STATE_DIR` are saved with the installation. See [resource settings](settings.md) for what CPU, memory and thread values control, and [age and gender](attributes.md) for using the estimates.

## Which value applies

For each resource setting, the installer uses the first value it finds:

<ol class="fl-flow fl-flow--numbered">
<li><strong>Option</strong>A command-line option, such as <code>--cpus</code></li>
<li><strong>Variable</strong>The matching environment variable</li>
<li><strong>Saved</strong>The value saved by the last start or restart</li>
<li class="fl-flow__accent"><strong>Default</strong>The value in the reference table</li>
</ol>

Age and gender have no command-line options, so their order starts at the variable. The installation directory comes from `--state-dir`, then `FL_EVAL_STATE_DIR`, then the default. It is never saved.

`start` and `restart` save the resulting CPU, memory, thread, age, gender and port settings in the installation directory. Later restarts reuse them, so you only set a value when you want to change it.

!!! tip "Set a value for one command"
    Put the variable in front of the command, as in the examples below. An `export` stays in effect for every later command in that shell and applies again on each restart.

## Set values at installation

Set the values when you start the service with the signed license:

```bash
FL_CPUS=4 FL_MEMORY_LIMIT=12g ./install.sh start --license site-license.json
```

To enable age estimates from the first start and use another port:

```bash
FL_ENABLE_AGE=true ./install.sh start --license site-license.json --port 18082
```

## Change values with a restart

A restart applies new values and briefly interrupts requests.

```bash
FL_SDK_THREADS=2 ./install.sh restart
FL_SDK_THREADS=auto ./install.sh restart
FL_ENABLE_GENDER=true ./install.sh restart
FL_ENABLE_AGE=false FL_ENABLE_GENDER=false ./install.sh restart
```

When both are given, the option wins. This restart uses 2 CPUs:

```bash
FL_CPUS=4 ./install.sh restart --cpus 2
```

Renewing a license keeps the saved settings and does not apply new values. Run a restart afterwards to change them.

## Use a custom installation directory

The installation directory holds the installation identity, license, API key and saved settings. By default it is `$HOME/face-liveness-evaluation`.

To use another location, choose a persistent local directory that the installing account can write to. Avoid temporary or removable storage. The installer creates the directory if it does not exist.

```bash
export FL_EVAL_STATE_DIR=/srv/face-liveness/state
./install.sh prepare
./install.sh start --license site-license.json
./install.sh status
```

The API key is then at `$FL_EVAL_STATE_DIR/api-key.txt`, and the activation request at `$FL_EVAL_STATE_DIR/activation-request.json`.

!!! warning "Use the same directory every time"
    Point every command at the same directory: `prepare`, `start`, `restart`, `renew`, `status`, `logs`, `stop` and `backup`. Set `FL_EVAL_STATE_DIR` again in each new shell, or pass `--state-dir` each time. A command run against another directory does not find the installation. Running `prepare` there creates a new installation identity, which needs a new license from your vendor.

<div class="fl-next" markdown>
[Resource settings](settings.md)
[Manage the service](operations.md)
</div>
