# Formats and decoding limits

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

## EXIF orientation

The oriented functions read the first valid orientation from JPEG APP1
Exif segments, PNG `eXIf` chunks or lossless WebP `EXIF` chunks. WebP
can store raw TIFF data or include the six-byte Exif identifier.
The functions accept either TIFF byte order and all eight values of
the Orientation tag in the main image directory (IFD0). Missing or invalid
orientation data leaves the pixels in stored order. The decoder ignores
thumbnail directories.

Reflections and half turns use constant extra space. A transpose, including
a quarter turn, uses a temporary bit per pixel. No second bitmap is needed.
Run `jihoop test orientation` to compare the displayed pixels with the
stored ones.

## PNG working memory

For non-interlaced 8-bit RGBA, the decoder inflates directly into the bitmap
allocation with one spare byte per row for the filter. The returned rows
are tightly packed. The decoder reads a single IDAT payload directly from
the input. For split streams it copies only the compressed bytes.

Run `jihoop test png/rows png/adam7` to check the RGBA channels for
both ordinary and interlaced rows.

## PNG output

[Save a frame](bitmap.md#save-a-frame) as a non-interlaced 8-bit PNG.
The encoder uses grayscale when red, green and blue agree for every pixel.
It omits alpha only when all pixels are opaque. It preserves the bitmap's
sample values and row order. Metadata and animation are left out.

The encoder chooses a filter for each row. Its temporary buffers include
the filtered rows, two packing rows and a zlib stream. The output is
limited to 64 MiB including the signature and chunk headers. A larger
bitmap can fit when the filtered rows compress well. An oversized file
returns `null` without leaving a partial buffer in the caller's arena.
The original bitmap and encoded bytes have independent lifetimes.

Run `jihoop test encode/channels encode/filters encode/limits encode/compressed`
to check color types, all five filters and the file size limit.

## Compressed BMP

Windows RLE4 and RLE8 files store palette indices from the bottom row up.
They need a positive height and a compressed byte count in `biSizeImage`.
The decoder accepts repeated runs, word-aligned literal runs and position
deltas. Skipped pixels use palette entry zero. The output is top-down
RGBA8 with opaque alpha, just like an uncompressed palette BMP.

In `tests/data/rle8.bmp`, a delta skips part of the middle rows. Run
`jihoop run examples/pixel.jhp -- tests/data/rle8.bmp` to check the top-right
pixel. It prints `RGBA 255 0 0 255`.

## Pixel budget

Pass a positive pixel limit to `decode_limited`. A 2 × 2 input requires at least 4 pixels even if every pixel is transparent. The largest allowed area is `image.MAX_PIXELS` (8192 × 8192). A smaller budget helps when many images share the same cache.
