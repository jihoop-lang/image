# image 0.4.0

[Manual](https://jihoop-lang.github.io/image/) · [Korean](README.ko.md) · [Public API](mod.jhp) · [Example](examples/info.jhp) · [Test plan](tests/main.jhp)

Read image files into RGBA8 pixels and write PNGs in Jihoop. The only package dependency
is [compress](https://github.com/jihoop-lang/compress), also written in
Jihoop. The library works without a window, GPU or system image codecs.

## Add to a project

Use Git and [Jihoop 0.30.0](https://jihoop-lang.github.io/jihoop/#install) or later.
Run these commands in the directory containing `project.jhp`.

```sh
jihoop tool search image
jihoop add image
```

The short name selects `main`, just like
`jihoop add image git https://github.com/jihoop-lang/image.git branch main`.
Commit `project.jhp` and `jihoop.lock` together.

## Read an image

```jihoop
import image
import std.io { print_int, println }

fn main(argc: i64, argv: **u8) -> i64 {
    if argc != 2 { return 1 }
    let b = image.load(argv[1])
    if b == null { return 2 }
    print_int(b.width)
    println(" pixels wide")
    image.free(b)
    0
}
```

Use `image.decode(data, bytes)` for a readable memory buffer. Both calls
detect the format from the contents and return an owned `*image.Bitmap`
or `null` on failure. Release the input immediately after the call.
`b.pixels` holds `b.width * b.height * 4` bytes in row order from the top
left, with straight alpha and no padding. Call `image.free(b)` once.

Use `image.load_limited(path, max_pixels)` for a file or
`image.decode_limited(data, bytes, max_pixels)` for a memory buffer.
The decoder checks the area before allocating the raster or expanding
image data. For example, a 640 × 480 image needs at least 307,200 pixels.
A smaller budget returns `null`. The input and per-axis limits still apply.

## Display a photograph

For a viewer, use `image.load_oriented(path, max_pixels)` or
`image.decode_oriented(data, bytes, max_pixels)`. They apply EXIF orientation
in JPEG, PNG and lossless WebP before returning the bitmap. A 19 × 17
image marked for a clockwise quarter turn becomes 17 × 19. The same
323-pixel limit covers both. Keep using `load` or `decode` when you need
the pixels in stored order.

A viewer that also plays GIFs can use `image.open_oriented(path, max_pixels)`
or `image.open_bytes_oriented(data, bytes, max_pixels)`. Read dimensions
from `s.current` and call `image.close(s)` when done. GIF timing and frame
order stay the same.

Compare the dimensions of your own photo with the inspector.

```sh
jihoop run examples/info.jhp -- photo.jpg
jihoop run examples/info.jhp -- --oriented photo.jpg
```

## Play a GIF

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

Use `image.open_limited(path, max_pixels)` for a file or
`image.open_bytes(data, bytes, max_pixels)` for a memory buffer. The limit
applies to the full logical screen of a GIF, even if a frame updates only
a few pixels. Both return `null` on failure. You can release the input buffer
as soon as `open_bytes` returns. The default `open` uses `image.MAX_PIXELS`.
See `jihoop test codecs/files codecs/memory`.

For a cache, count `s.current.width * s.current.height * 4` bytes for the
bitmap plus `image.working_bytes(s)` for retained GIF input, descriptors
and work buffers. The latter is zero for still images. These sizes exclude
allocator overhead and any texture uploaded by the caller.

## Write a PNG

Use `image.encode_png(arena, bitmap)` to encode one frame. Its bytes belong
to the supplied arena. The caller keeps the original bitmap. The encoder
preserves the RGBA bytes, including color under fully transparent pixels.
See [save a frame](docs/bitmap.md#save-a-frame) for the complete example
and error handling.

From this checkout, convert the sample WebP into a new file.

```sh
jihoop build convert
out/to-png tests/data/rgba.webp out/converted.png
```

The [converter](examples/to_png.jhp) uses the first frame of a GIF. It
refuses to overwrite existing files.

## Decode QOI in checked Jihoop

[The native decoder](src/qoi.jhp) imports `pixelOffset` and `runLength`
from [qoi.jihoop](qoi.jihoop). Both decoders use the same checked rules
for cache placement and repeat counts. The checked module decodes all six QOI
opcodes. `decodeQoi(&mut input, maxPixels)` returns `Option(Bitmap)` and
requires only `State` and `Alloc`. A successful result has `width`, `height`
and an independent `pixels` string containing straight RGBA8, including
embedded zero bytes. The decoder borrows the payload as a checked window.
After validating dimensions and pixel budget, it makes one allocation.
`splitAt` lends the first 256 bytes to the color cache and the rest to
the raster. A cache write cannot cross into the output.

The [command](examples/qoi.jihoop) writes raw RGBA8 to standard output.
Redirect it to a new file. The fixture below produces 16 bytes. A limit of
three rejects it with exit code 2 and no pixel output.

```sh
jihoop build checked_qoi --offline -O3
out/checked-qoi tests/data/rgba.qoi 4 > out/sample.rgba
jihoop test --offline -O3 checked
```

The command defaults to 307,200 pixels. Its checked file reader accepts
up to 16 MiB. The in-memory decoder keeps the library's 64 MiB input
limit and 8192-pixel axis limit. Three checked paths establish that color
deltas preserve alpha, an opcode emits at most 62 pixels, and every
cache offset is a multiple of four between 0 and 252. To check the
statements independently, run these commands after the build.

```sh
jihoop check --offline --cubical-proof out/qoi.jcube qoi.jihoop
jihoop check --offline --cubical-goals out/qoi.jgoals qoi.jihoop
jproof out/qoi.jcube out/qoi.jgoals
```

## Formats

| Input | Supported decoding |
| --- | --- |
| PNG | Grayscale, RGB, indexed color, alpha and tRNS, including packed samples, 16-bit samples and Adam7 |
| JPEG | 8-bit Huffman sequential and progressive scans, restart markers, grayscale, RGB, YCbCr, CMYK and YCCK |
| BMP | Windows DIB headers of 40 bytes or more, uncompressed 1/4/8/16/24/32-bit, RLE4 and RLE8 palettes, 16/32-bit channel masks |
| QOI | RGB and RGBA |
| GIF | Animation, local and global palettes, transparency and interlacing |
| WebP | Static lossless VP8L, up to 4096 prefix groups |

Inputs are limited to 64 MiB and 8192 pixels per axis. By default the
decoder keeps the stored orientation. The oriented functions also handle
EXIF reflections and rotations. ICC profiles and gamma correction are
unsupported. JPEG rounding and chroma interpolation can differ
slightly between decoders. Lossy WebP, animated WebP and AVIF are unsupported.

## Check a change

From the image checkout, build the example that prints the width and
height. To fetch the dependency from a sibling checkout, use
`jihoop fetch --local compress ../compress`.

```sh
jihoop fetch
jihoop run examples/info.jhp -- tests/data/rgba.png
jihoop run examples/pixel.jhp -- tests/data/rgba.png
```

This works on Linux x86-64 and AArch64, macOS on Apple Silicon and
Windows x64. The inspector prints `2 pixels wide` and `2 pixels high`.
On WASI Preview 1, preopen the fixture directory for file access.
For a buffer already in memory, use `image.decode` or `image.open_bytes`.

The [pixel example](examples/pixel.jhp) reads the top-right pixel under
a 307,200-pixel limit and prints `RGBA 0 255 0 128`. The green channel
stays at 255 even with partial transparency. Try changing the limit to
three pixels, then four, and compare the results.

For a compressed BMP, try `jihoop run examples/pixel.jhp -- tests/data/rle4.bmp`.
The top-right pixel is blue (`RGBA 0 0 255 255`). Run `jihoop test bmp`
to check both [run-length formats](docs/formats.md#compressed-bmp).

Run `jihoop test examples/info examples/pixel encode/convert` to check the programs.
`jihoop test targets/cross` checks their executable
formats on all five targets.

Use `jihoop -C image test --list` and `jihoop -C image test --show codecs/scans`.
Run `jihoop -C image test decoder/prefixes codecs/png codecs/scans` for
truncation, transparency and JPEG restart coverage. After updating the gui
dependency, use `jihoop -C gui test images/files` to verify Vulkan readback.

The VP8L implementation follows the [WebP lossless bitstream specification](https://developers.google.com/speed/webp/docs/webp_lossless_bitstream_specification).
