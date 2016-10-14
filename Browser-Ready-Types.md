# `image/x-pixels; format=r8g8b8a8`
This format is compatible with the `.data` array in an [`ImageData`](https://developer.mozilla.org/en/docs/Web/API/ImageData) object for a `<canvas>`.

# `audio/x-samples; format=f32`
This format is compatible with the `source` and `destination` arrays given to [`.copyToChannel()`](https://developer.mozilla.org/en-US/docs/Web/API/AudioBuffer/copyToChannel) and [`.copyFromChannel()`](https://developer.mozilla.org/en-US/docs/Web/API/AudioBuffer/copyFromChannel) methods of [`AudioBuffer`](https://developer.mozilla.org/en-US/docs/Web/API/AudioBuffer).

Required parameters:
+ `rate`: sample rate, e.g. `44100`, `22050`

Optional parameters:
+ `channel`: `left`, `right`, `mono` _(default)_
+ `loop`:
 + `true`, `false` _(default)_
 + the **number** of samples to loop back from the end
