
# Binary Types

## `image/x-pixels; format=r8g8b8a8`
This format is compatible with the `.data` array in an [`ImageData`](https://developer.mozilla.org/en/docs/Web/API/ImageData) object for a `<canvas>`.

## `audio/x-samples; format=f32`
This format is compatible with the `source` and `destination` arrays given to [`.copyToChannel()`](https://developer.mozilla.org/en-US/docs/Web/API/AudioBuffer/copyToChannel) and [`.copyFromChannel()`](https://developer.mozilla.org/en-US/docs/Web/API/AudioBuffer/copyFromChannel) methods of [`AudioBuffer`](https://developer.mozilla.org/en-US/docs/Web/API/AudioBuffer).

Required parameters:
+ `rate`: sample rate, e.g. `44100`, `22050`

Optional parameters:
+ `channel`: `left`, `right`, `mono` _(default)_
+ `loop`:
 + `true`, `false` _(default)_
 + the **number** of samples to loop back from the end

# Text-Based Types

## `image/svg+xml`
The instructions to construct a vector-based image, converted into an `<svg>` document.

## `text/plain; charset=utf-8`
A text document with no styling or hyperlinks, and manual word-wrapping.

Optional parameters:
+ `display-width`: intended width, in characters, that the document was meant to be displayed at

## `text/html; charset=utf-8`
A text document with styling, internal hyperlinks, and/or requires automatic word wrapping.

Embedded images and other resources are likely to be Base64-encoded. _((**TODO:** investigate using blob URLs, or "serving from" a [[Volume]] -- service workers?))_
