# How it works

Passive verification checks one image for signs of a live presentation. The person takes a selfie without following a movement challenge.

<ol class="fl-flow fl-flow--numbered">
<li><strong>Capture app</strong>Takes the selfie and sends it to your backend.</li>
<li><strong>Your backend</strong>Uploads the file with the API key.</li>
<li class="fl-flow__accent"><strong>Local API</strong>Returns a decision or an error.</li>
<li><strong>Next step</strong>Your backend tells the app how to continue.</li>
</ol>

Keep the API key on your backend. Processing runs on the host CPU, and the service does not need an internet connection once it is activated.

!!! note "Liveness is not identity"
    A `live` result shows the image looks like a live presentation. It does not establish whose face it is. Combine it with your own identity checks.

## What you receive

| Delivered item | Purpose |
|---|---|
| Docker image | The verification service, loaded by the installer |
| Model package | Model files used by the service |
| `install.sh` | Prepares, activates, starts and manages the installation |

## Plan an evaluation

Choose the host first. The installer generates an activation request there. Your vendor returns a signed license for that installation. You can then start the service offline.

<div class="fl-next" markdown>
[Check the host requirements](requirements.md)
[Understand the decisions](results.md)
</div>
