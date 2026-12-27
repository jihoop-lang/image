# Read the pixels of a bitmap

## Install the package

Use Git and a [Jihoop build from main](https://github.com/jihoop-lang/jihoop/tree/main).
The package catalog was added after `v0.19.0`. Beside `project.jhp`, run

```sh
jihoop tool search image
jihoop add image
```

The short name selects `main`, just like
`jihoop add image git https://github.com/jihoop-lang/image.git branch main`.
To select image 0.2.2 and its compress 0.1.2 dependency instead, run
`jihoop add image git https://github.com/jihoop-lang/image.git tag v0.2.2`.
Commit `project.jhp` and `jihoop.lock` together.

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

## Find a pixel

Download the [sample PNG](@/rgba.png) or open `tests/data/rgba.png`. For coordinates inside the bitmap, the red channel starts at `4 * (y * b.width + x)`. Add 1, 2 or 3 to read green, blue or alpha. At (1, 0), the alpha byte is at offset 7. It is 128, while green remains 255.

![RGBA8](@/pixels.svg)
