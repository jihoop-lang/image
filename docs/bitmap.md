# Read the pixels of a bitmap

## Install the package

Use Git and [Jihoop main](https://github.com/jihoop-lang/jihoop/tree/main).
Run these commands in the directory containing `project.jhp`.

```sh
jihoop tool search image
jihoop add image
```

The short name selects `main`, just like
`jihoop add image git https://github.com/jihoop-lang/image.git branch main`.
Commit `project.jhp`. Run `jihoop fetch` to refresh `main`.

## Load and release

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

## Find a pixel

Download the [sample PNG](@/rgba.png) or open `tests/data/rgba.png`. For coordinates inside the bitmap, the red channel starts at `4 * (y * b.width + x)`. Add 1, 2 or 3 to read green, blue or alpha. At (1, 0), the alpha byte is at offset 7. It is 128, while green remains 255.

![RGBA8](@/pixels.svg)

## Save a frame

Use `image.encode_png(a, b)` with a bitmap from `image.load` or a borrowed
frame such as `s.current`. The result is a `*std.arena.Buffer` owned by
`a`. You can release the original bitmap or advance the sequence before
writing the PNG. Keep the arena alive until the write finishes.

```jihoop
import image
import std.arena as mem
import std.file

fn main(argc: i64, argv: **u8) -> i64 {
    if argc != 3 { return 1 }
    let b = image.load(argv[1])
    if b == null { return 2 }
    let a = mem.arena()
    let png = image.encode_png(a, b)
    image.free(b)
    let saved = png != null && file.write_new(argv[2], png.data, png.len)
    mem.release(a)
    if saved { 0 } else { 3 }
}
```

`encode_png` returns `null` for a missing bitmap, missing pixels, invalid
dimensions or an encoded file larger than 64 MiB. For a bitmap you assemble
yourself, provide at least `width * height * 4` readable RGBA8 bytes.
`file.write_new` refuses to replace an existing file.

From the image checkout, try the converter on a GIF's first frame.

```sh
jihoop build convert
out/to-png tests/data/dispose.gif out/first.png
jihoop run examples/info.jhp -- out/first.png
```
