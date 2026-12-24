# Formats and decoding limits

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

## Pixel budget

Pass a positive pixel limit to `decode_limited`. A 2 × 2 input requires at least 4 pixels even if every pixel is transparent. The largest allowed area is `image.MAX_PIXELS` (8192 × 8192). A smaller budget helps when many images share the same cache.
