# Handle decisions

A label describes the service's assessment of the image. It does not identify the person.

## Live and spoof presentations

<div class="fl-figs fl-figs--wide" markdown>
<figure class="fl-fig" markdown>
![A person in front of the camera](assets/images/frame-good.svg){ width="200" height="240" }
<figcaption><strong><span class="fl-dot fl-dot--ok"></span>Live presentation</strong>The person is in front of the camera.</figcaption>
</figure>
<figure class="fl-fig" markdown>
![A hand holding a printed photo of a face up to the camera](assets/images/present-print.svg){ width="200" height="240" }
<figcaption><strong><span class="fl-dot fl-dot--bad"></span>Printed photo</strong>An example of a spoof attempt.</figcaption>
</figure>
<figure class="fl-fig" markdown>
![A hand holding a phone that shows a face to the camera](assets/images/present-screen.svg){ width="200" height="240" }
<figcaption><strong><span class="fl-dot fl-dot--bad"></span>Screen replay</strong>A face shown on a phone or monitor.</figcaption>
</figure>
</div>

## Three outcomes

<div class="fl-outcomes">
<div class="fl-outcome fl-outcome--live"><div class="fl-outcome__title"><span class="fl-dot fl-dot--ok"></span>Live</div><span class="fl-outcome__meta">HTTP 200 · success: true · label: live</span><p>Continue with your identity checks.</p></div>
<div class="fl-outcome fl-outcome--spoof"><div class="fl-outcome__title"><span class="fl-dot fl-dot--bad"></span>Spoof</div><span class="fl-outcome__meta">HTTP 200 · success: true · label: spoof</span><p>Stop the flow or route it for review.</p></div>
<div class="fl-outcome fl-outcome--error"><div class="fl-outcome__title"><span class="fl-dot fl-dot--warn"></span>Unsuccessful</div><span class="fl-outcome__meta">HTTP 4xx or 5xx · success: false</span><p>No decision. Retake the selfie for capture problems; otherwise follow the <a href="../errors/">error code</a>.</p></div>
</div>

## Rules for your integration

- Both labels are valid HTTP 200 results.
- Treat an unknown label as unresolved.
- Do not retry a `spoof` as if the upload had failed.
- Never treat an error as `live`.

<div class="fl-next" markdown>
[Compare JSON examples](response.md)
[Handle service errors](errors.md)
</div>
