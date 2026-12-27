# Play a GIF one frame at a time

`image.load` and `image.decode` return the first frame. For playback,
call `image.open(path)`. Check the result for null and display the borrowed
bitmap `s.current`. While `s.has_next`, wait `s.delay_ms` milliseconds before
calling `image.advance(s)`. A false result while a frame is pending indicates
a decoding error. Copy pixels before advancing if you need to keep them.
Call `image.close(s)` once. Never free the borrowed bitmap separately.

A sequence keeps one logical screen and, when needed, a buffer to restore
the previous region. It respects GIF disposal and Netscape loop counts,
including infinite loops. There is a limit of 65,536 frame descriptors.
Static files have no next frame.

## Limit the playback area

Use `image.open_limited(path, max_pixels)` for a file or
`image.open_bytes(data, bytes, max_pixels)` for a memory buffer. The limit
applies to the full logical screen of a GIF, even if a frame updates only
a few pixels. Both return `null` on failure. You can release the input buffer
as soon as `open_bytes` returns. The default `open` uses `image.MAX_PIXELS`.
See `jbuild test codecs/files codecs/memory`.

## Size the cache

For a cache, count `s.current.width * s.current.height * 4` bytes for the
bitmap plus `image.working_bytes(s)` for retained GIF input, descriptors
and work buffers. The latter is zero for still images. These sizes exclude
allocator overhead and any texture uploaded by the caller.

## Connect a viewer

The [gui viewer](https://jihoop-lang.github.io/gui/images/) measures time in monotonic milliseconds. Open `tests/data/first.gif` in the gui checkout to try it. Pause updates while a tab is hidden.
