# Troubleshooting

## decode_limited returns null

Check the pixel budget. A 640 × 480 image needs 307,200 pixels. File and axis limits still apply. Renaming a file cannot change its encoding.

## A GIF stops on frame one

Use `image.open(path)` and check for null. Display `s.current`. While `s.has_next`, wait `s.delay_ms` milliseconds and call `image.advance(s)`. Stop on failure. The sequence owns the bitmap. Release it with `image.close(s)`.

[Inspect a PNG and read its pixels](start.md) · [Reference](https://github.com/jihoop-lang/image/blob/main/README.md)
