A **Playback** object is a queue of **Playback Frame** objects and a collection of **Playback Stream** objects.

## Methods

### `playback.queueFrame(frame)`
Adds the [[frame object|Playback#frames]] to the playback queue.

### `playback.openStream(stream)`
Attaches the [[stream object|Playback#streams]] to this playback. There must not already be an attached stream with the same `.name` property as this one.

All playback objects start with a `'playback'` stream already open. The stream object in that case is the same as the playback object.

### `playback.closeStream(identifier)`
Close the playback stream with the given identifier. The stream must currently exist, or an error is thrown.

Closing the `'playback'` stream terminates the entire playback, clears the queue and prevents further frames from being added to the queue.

## Properties

### `playback.name`
Always `'playback'`. This is the [[stream name|Playback#stream-name]] of the playback object.

### `playback.width`
### `playback.height`
It's possible to have multiple video streams of different sizes, and at different positions.
The total dimensions of the video space, if known. Individual video streams do not need to cover the entire video space.

These values will be `Infinity` if they are unknown.

### `playback.backgroundColor`
A CSS color-value string for the background of the video space. By default, it is transparent.

# Frames

## Frame Properties

### `frame.delay`
Time, in milliseconds, that should have elapsed since the previous frame in this stream.

### `frame.forStream`
Identifier string for the stream that this frame is meant to be a part of.

## Frame Methods

### `frame.enter(playback, stream)`
Method called to tell the frame that it is time for it to "go".

# Streams
Most of the properties and methods depend on the kind of stream:
+ [[Video Streams|Playback#video-streams]]
+ [[Audio Streams|Playback#audio-streams]]

## Stream Properties

### `stream.name`
Identifier string for the stream. It needs to be unique, but only in the context of this playback, not globally.

# Video Streams

## Video Stream Properties

### `video.width`
### `video.height`
Pixel dimensions of the video buffer.

### `video.top`
### `video.left`
Pixel offset from the top-left corner of the playback video space.

Usually there will be one video stream with the same `.width` and `.height` as the playback video space, and zero for `.top` and `.left`

### `video.zOrder`
Usually, multiple overlapping video streams are overlaid in the order they were added, with the most recently-added one on top. Setting this property allows a later-added video stream to appear underneath an earlier-added one.

### `video.isOpaque`
`true` if the video is guaranteed to have no transparent or semi-transparent pixels, `false` if not.

# Audio Streams

## Audio Stream Properties

### `audio.forChannel`
Should be `'left'`, `'right'` or `'mono'`.
