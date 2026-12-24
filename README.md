# image

[한국어](README.ko.md) · [Public API](mod.jhp) · [Example](examples/info.jhp) · [Test plan](tests/decoders.jtest)

Read image files into RGBA8 pixels in Jihoop. The only package dependency
is [compress](https://github.com/jihoop-lang/compress), also written in
Jihoop. Decoding works without a window, GPU or system image codecs.

## Run

With sibling checkouts of image and compress, run from the workspace root.

```sh
export PATH="$PWD/jbuild/out:$PWD/jihoop/out:$PATH"
(cd image && jihoop fetch --local compress ../compress)
jbuild -C image build
image/out/info image/tests/data/rgba.png
```

The example prints the width and height. For a new project with local
checkouts, add these dependencies in order to `jihoop.jihoop`. Run
`jihoop update compress --local ../compress` from the project directory
to select the local main branch. Keep the generated lock file.

```text
dep compress git "https://github.com/jihoop-lang/compress.git" branch "main"
dep image path "../image"
```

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

## Formats

| Input | Supported decoding |
| --- | --- |
| PNG | Grayscale, RGB, indexed color, alpha and tRNS, including packed samples, 16-bit samples and Adam7 |
| JPEG | 8-bit Huffman sequential and progressive scans, restart markers, grayscale, RGB, YCbCr, CMYK and YCCK |
| BMP | Windows DIB headers of 40 bytes or more, uncompressed 1/4/8/16/24/32-bit and 16/32-bit channel masks |
| QOI | RGB and RGBA |
| GIF | Animation, local and global palettes, transparency and interlacing |
| WebP | Static lossless VP8L, up to 4096 prefix groups |

Inputs are limited to 64 MiB and 8192 pixels per axis. The single-image API returns one
raster in stored orientation. It does not apply EXIF rotation, ICC profiles
or gamma correction. JPEG rounding and chroma interpolation can differ
slightly between decoders. Lossy WebP, animated WebP and AVIF are unsupported.

## Check a change

Use `jbuild -C image test --list` and `jbuild -C image test --show codecs/scans`.
Run `jbuild -C image test decoder/prefixes codecs/png codecs/scans` for
truncation, transparency and JPEG restart coverage. After updating the gui
dependency, use `jbuild -C gui test images/files` to verify Vulkan readback.

The VP8L implementation follows the [WebP lossless bitstream specification](https://developers.google.com/speed/webp/docs/webp_lossless_bitstream_specification).
