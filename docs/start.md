# Inspect a PNG and read its pixels

To add the library to your project, use [jihoop add image](bitmap.md).
To try the inspector, use the image checkout with Git and
[Jihoop 0.20.0](https://jihoop-lang.github.io/jihoop/#install) or later.
The first command fetches the locked compress dependency.

## Check the result

```sh
jihoop fetch
jihoop run examples/info.jhp -- tests/data/rgba.png
jihoop run examples/pixel.jhp -- tests/data/rgba.png
```

Expect 2 pixels wide and 2 pixels high. That is 16 bytes with no row padding. In your program, check `image.load(path)` for null, read `b.pixels` and call `image.free(b)` once. For memory input use `image.decode(data, bytes)`.

The second example prints `RGBA 0 255 0 128` for the top-right pixel.
Open `examples/pixel.jhp` and replace `640 * 480` with `3`, then `4`.
The 2 × 2 image needs exactly four pixels. A smaller budget makes
`image.load_limited` return `null`.

![Four pixels in the sample and their RGBA bytes](@/pixels.svg)

[Troubleshooting](troubleshooting.md)
