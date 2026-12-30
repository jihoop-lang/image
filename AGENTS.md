# Working on image

Read the [README](README.md), check `git status` and preserve local edits.

- Keep [mod.jhp](mod.jhp) independent of GUI libraries, displays, GPUs and
  system codecs. Detect formats from bytes and check limits before allocation.
- Return tightly packed, top-down RGBA8 with straight alpha. A sequence owns
  its current bitmap. The viewer controls playback timing.

Fetch missing pins with `jihoop fetch --locked`. For decoder changes, start
with `jihoop test --offline decoder/invalid codecs/png`.
Leave full suites to CI. Push only when authorized. Monitor CI only on request.

Use the relevant section of [AGENTS-full.md](AGENTS-full.md) for
[pixel ownership](AGENTS-full.md#pixel-ownership),
[focused checks](AGENTS-full.md#focused-checks),
[shared tools](AGENTS-full.md#shared-tools)
or [tests and CI](AGENTS-full.md#tests-and-ci).
