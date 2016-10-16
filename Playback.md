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

## Stream Properties

### `stream.name`
Identifier string for the stream.
