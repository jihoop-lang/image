# image

Decode files and memory buffers into RGBA pixels without a window or GPU.

- [Read a PNG](start.md)
- [Examples](#examples)

## Guides

- [Read pixels](bitmap.md) ![](@/jihoop/picture.svg) Load a bitmap, find a pixel by its coordinates and free the buffer.
- [Play a GIF](playback.md) ![](@/jihoop/film.svg) Schedule each frame, handle looping and account for memory.
- [Formats and limits](formats.md) ![](@/jihoop/folder.svg) Check support for PNG, JPEG, BMP, QOI, GIF and lossless WebP.

## Examples

The sample PNG has four pixels. See how alpha affects the second and third pixels.

### Four pixels

![The four pixels and their RGBA values](@/pixels.svg)

The blue pixel has alpha 0. Its blue channel is still 255. [Read pixels →](bitmap.md)

### Load a file

```jihoop
let b = image.load("tests/data/rgba.png")
if b == null { return 1 }
let alpha = b.pixels[7]
image.free(b)
return alpha as i64
```

In the image checkout, the second pixel has alpha 128. [Read pixels →](bitmap.md)

### Set a pixel budget

```jihoop
let max_pixels = 640 * 480
let b = image.decode_limited(data, bytes, max_pixels)
if b == null { return 1 }
image.free(b)
```

A 640 × 480 raster needs 307,200 pixels, or 1,228,800 bytes in RGBA8. [Formats and limits →](formats.md)

## Resources

- [Troubleshooting](troubleshooting.md) Investigate a failed decode or a still GIF.
- [gui](https://jihoop-lang.github.io/gui/) Fit a decoded image into a window.
- [compress](https://jihoop-lang.github.io/compress/) Read the compressed streams inside PNG files.
- [GitHub ↗](https://github.com/jihoop-lang/image) Browse the image source, examples and test plan.
