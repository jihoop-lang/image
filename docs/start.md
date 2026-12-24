# Inspect a PNG and read its pixels

From the image checkout, build the inspector with Jihoop and jbuild. The first command fetches the locked compress dependency.

## Check the result

```sh
jihoop fetch
jbuild build
out/info tests/data/rgba.png
```

Expect 2 pixels wide and 2 pixels high. That is 16 bytes with no row padding. In your program, check `image.load(path)` for null, read `b.pixels` and call `image.free(b)` once. For memory input use `image.decode(data, bytes)`.

![Four pixels in the sample and their RGBA bytes](@/pixels.svg)

[Troubleshooting](troubleshooting.md)
