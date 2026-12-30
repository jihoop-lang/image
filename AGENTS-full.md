# image development guide

## Pixel ownership

Implement codecs in Jihoop. Check input lengths, dimensions, pixel limits
and output bounds before reading fields, allocating storage or expanding
runs. Reject malformed input and release temporary storage on every exit.
Document each supported subset in [Formats](README.md#formats) and add
a small fixture with expected pixels.

- `load` and `decode` return an owned bitmap or `null`. Keep stored order by
  default. Only the oriented functions apply EXIF rotations and reflections.
  Preserve straight alpha, including RGB at zero alpha, through PNG encoding.
- A [sequence](README.md#play-a-gif) owns its current bitmap. Copy any pixels
  needed beyond an advance and close the sequence once. Apply limits to the
  logical screen. The viewer chooses when to advance.
- Keep filtering, palettes, sampling and color conversion here. Delegate
  shared DEFLATE, zlib and prefix codes to compress. The gui package owns
  scaling, premultiplication and graphics resources.

## Focused checks

Use `jihoop fetch --locked` or `jihoop fetch --local compress DIR` with a
local compress checkout. Run `jihoop build --offline` and then
`out/info tests/data/rgba.png` for the inspector. It should report 2 by 2.

| Change | Cases |
| --- | --- |
| Limits and truncation | `decoder/invalid`, `decoder/prefixes` |
| PNG samples and alpha | `codecs/png`, `codecs/interlace`, `encode/channels` |
| JPEG scans and restart markers | `codecs/jpeg`, `codecs/scans` |
| Lossless WebP transforms | `codecs/webp` |
| GIF disposal, delays and loops | `codecs/playback` |
| Orientation metadata | `orientation/jpeg`, `orientation/png`, `orientation/webp` |
| Standalone tools | `examples/info`, `examples/pixel`, `encode/convert` |

For a shared change, verify the selected image commit with `jihoop path image`
in the gui checkout. Run `jihoop test --offline images/files` there with
a Vulkan driver to check file rendering.

## Shared tools

Look for problems in dependencies even when only this project shows them.
When you copy a helper, rely on a private API, pack typed values into an
integer or rebuild arguments as text, reduce the problem to a small example.
Check the public API, the revision in use and other callers. Prefer an
existing operation and improve its examples if it was hard to find.

Trace an incorrect PNG pixel through filtering here before changing the
shared inflater. A failing compressed stream belongs in compress. Recheck
the image fixture against the selected compress commit.

Fix shared behavior in the component that owns it. Use the smallest useful
change here and test both the owner and the original workflow, including
boundaries and failures. Remove obsolete workarounds. If an upstream fix
is out of scope or its source is unavailable, report the reproducer, impact,
paths, proposed fix and when any remaining workaround can go.

Treat `.jihoop/deps` as a cache. Edit the source checkout. From the consumer
use `jihoop path NAME` to check resolution and `jihoop fetch --local NAME DIR`
to fetch a locked commit. Use `jihoop update NAME --local DIR` to select a
new local commit when intended. Verify the revision before testing.

## Tests and CI

Keep the entry, dependencies and resources in [project.jhp](project.jhp),
targets in [build.jhp](build.jhp) and repeatable jobs in [ci.jhp](ci.jhp).
Write scripts and helpers in Jihoop. Use `std.task` with separate arguments.
Register one file per topic with `pub import` in `tests/main.jhp` or use
`tests/optional.jhp` for groups that need extra tools. Use `std.testing` and
put shared helpers under `testing/`. Do not add private runners.

Give each `pub fn test_name` a stable ID, a short behavior description and
an observable expectation. Use `jihoop test --groups`, `jihoop test --list`
and `jihoop test --show GROUP/CASE` to choose cases. Run each new case by
ID and its group when relevant. Check affected script modes and arguments.
Write guides, default docs and examples in English. Put Korean translations
in `*.ko.md` or `docs/ko/`. Test behavior independently of each edition's
examples. Check changed links, examples and workflow commands.

In each checkout, read the README and local instructions, check Git status
and preserve local work. Reuse valid caches. Leave full suites,
installation sweeps and unrelated optional checks to CI unless requested
or needed to reproduce a failure. Push commits or tags only when authorized.
Report the commit or tag, local results and an Actions link. Leave CI,
deployments and releases running unless asked to monitor them.
