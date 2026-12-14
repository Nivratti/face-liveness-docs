---
title: Face Liveness
hide: [navigation, toc]
---

<section class="fl-hero">
<div class="fl-hero__text">
<p class="fl-hero__eyebrow">Self-hosted · REST API 3.0</p>
<h1>Face <span>Liveness</span></h1>
<p class="fl-hero__lead">Check a single selfie for signs of a live person. The service runs on your own Linux host and returns a decision through a local REST API, without asking the person to blink or turn.</p>
<div class="fl-actions">
<a class="md-button md-button--primary" href="install/">Get started</a>
<a class="md-button" href="verify/">Explore the API</a>
</div>
</div>
<figure class="fl-hero__art"><img src="assets/images/hero.svg" alt="A selfie on a phone is sent to a self-hosted service, which returns a live result" width="440" height="330"></figure>
</section>

<ul class="fl-caps" aria-label="Capabilities">
<li><strong><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewBox="0 0 24 24"><path d="M3 7V5a2 2 0 0 1 2-2h2M17 3h2a2 2 0 0 1 2 2v2M21 17v2a2 2 0 0 1-2 2h-2M7 21H5a2 2 0 0 1-2-2v-2M8 14s1.5 2 4 2 4-2 4-2M9 9h.01M15 9h.01"/></svg> Passive</strong>One selfie. No blink, turn or other challenge.</li>
<li><strong><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewBox="0 0 24 24"><rect width="20" height="8" x="2" y="2" rx="2" ry="2"/><rect width="20" height="8" x="2" y="14" rx="2" ry="2"/><path d="M6 6h.01M6 18h.01"/></svg> Self-hosted</strong>Runs in Docker on a Linux host you control.</li>
<li><strong><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewBox="0 0 24 24"><path d="M8 3H7a2 2 0 0 0-2 2v5a2 2 0 0 1-2 2 2 2 0 0 1 2 2v5c0 1.1.9 2 2 2h1M16 21h1a2 2 0 0 0 2-2v-5c0-1.1.9-2 2-2a2 2 0 0 1-2-2V5a2 2 0 0 0-2-2h-1"/></svg> REST API</strong>One multipart upload, one JSON response.</li>
<li><strong><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewBox="0 0 24 24"><path d="M12 20v2M12 2v2M17 20v2M17 2v2M2 12h2M2 17h2M2 7h2M20 12h2M20 17h2M20 7h2M7 20v2M7 2v2"/><rect width="16" height="16" x="4" y="4" rx="2"/><rect width="8" height="8" x="8" y="8" rx="1"/></svg> CPU inference</strong>Runs on the host CPU. No GPU required.</li>
<li><strong><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewBox="0 0 24 24"><path d="M12 20h.01M8.5 16.429a5 5 0 0 1 7 0M5 12.859a10 10 0 0 1 5.17-2.69M19 12.859a10 10 0 0 0-2.007-1.523M2 8.82a15 15 0 0 1 4.177-2.643M22 8.82a15 15 0 0 0-11.288-3.764M2 2l20 20"/></svg> Offline</strong>Activate with a signed license file. No internet needed to run.</li>
</ul>

<h2 class="fl-section-title" id="how-verification-works">How verification works</h2>

<ol class="fl-flow fl-flow--numbered">
<li><strong>Capture</strong>Your app takes one selfie.</li>
<li><strong>Your backend</strong>Adds the API key and forwards the image.</li>
<li class="fl-flow__accent"><strong>Face Liveness</strong>Checks the image on your host.</li>
<li><strong>Decision</strong><code>live</code>, <code>spoof</code> or an error with a recovery action.</li>
</ol>

<h2 class="fl-section-title" id="start-here">Start here</h2>

<div class="fl-cards">
<a class="fl-card" href="install/"><span class="fl-card__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewBox="0 0 24 24"><rect width="20" height="8" x="2" y="2" rx="2" ry="2"/><rect width="20" height="8" x="2" y="14" rx="2" ry="2"/><path d="M6 6h.01M6 18h.01"/></svg></span><span class="fl-card__title">Install with Docker</span><span class="fl-card__text">Prepare the host, activate the license and start the service.</span></a>
<a class="fl-card" href="quickstart/"><span class="fl-card__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewBox="0 0 24 24"><path d="M12 19h8M4 17l6-6-6-6"/></svg></span><span class="fl-card__title">Send a first request</span><span class="fl-card__text">Check readiness and verify a selfie with cURL.</span></a>
<a class="fl-card" href="verify/"><span class="fl-card__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewBox="0 0 24 24"><path d="M8 3H7a2 2 0 0 0-2 2v5a2 2 0 0 1-2 2 2 2 0 0 1 2 2v5c0 1.1.9 2 2 2h1M16 21h1a2 2 0 0 0 2-2v-5c0-1.1.9-2 2-2a2 2 0 0 1-2-2V5a2 2 0 0 0-2-2h-1"/></svg></span><span class="fl-card__title">API reference</span><span class="fl-card__text">Request options, response fields and error codes.</span></a>
<a class="fl-card" href="capture/"><span class="fl-card__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewBox="0 0 24 24"><path d="M13.997 4a2 2 0 0 1 1.76 1.05l.486.9A2 2 0 0 0 18.003 7H20a2 2 0 0 1 2 2v9a2 2 0 0 1-2 2H4a2 2 0 0 1-2-2V9a2 2 0 0 1 2-2h1.997a2 2 0 0 0 1.759-1.048l.489-.904A2 2 0 0 1 10.004 4z"/><circle cx="12" cy="13" r="3"/></svg></span><span class="fl-card__title">Capture guidance</span><span class="fl-card__text">Framing and head pose that avoid retakes.</span></a>
<a class="fl-card" href="examples/"><span class="fl-card__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewBox="0 0 24 24"><path d="m18 16 4-4-4-4M6 8l-4 4 4 4M14.5 4l-5 16"/></svg></span><span class="fl-card__title">Code examples</span><span class="fl-card__text">Python, JavaScript, Java, C# and PHP clients.</span></a>
<a class="fl-card" href="help/"><span class="fl-card__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewBox="0 0 24 24"><circle cx="12" cy="12" r="10"/><path d="m4.93 4.93 4.24 4.24M14.83 9.17l4.24-4.24M14.83 14.83l4.24 4.24M9.17 14.83l-4.24 4.24"/><circle cx="12" cy="12" r="4"/></svg></span><span class="fl-card__title">Troubleshooting</span><span class="fl-card__text">Symptoms, causes and recovery steps.</span></a>
</div>
