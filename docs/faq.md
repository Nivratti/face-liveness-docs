# Common questions

## Does verification require a GPU?

No. The service runs on a compatible [CPU host](requirements.md).

## Can I use the service offline?

Yes. Exchange the activation request and signed license through your agreed channel. Keep the host clock accurate and arrange [renewal](license.md) before expiry.

## Which image formats can I send?

JPEG is recommended. PNG, WebP and BMP are also supported. Uploads are limited to 20 MiB by default. See [image requirements](verify.md#image-requirements).

## Can I call the API from a phone?

Send the image to your backend over a protected connection. Have the backend call the service on the same host. A phone's localhost address points to the phone itself.

## Are selfies saved?

Image saving is disabled by default. This does not turn off all records: the service still keeps an audit record of each verification request and its result on the host. Check your own application's logging and storage separately.

## Why did a spoof return HTTP 200?

The request completed and produced a decision. [Use the label](results.md) to choose your next step.
