# Changelog

All notable changes to this fork are documented here. This is a community
maintenance fork of [sebastian-s-beckmann/obs-mac-backgroundremoval](https://github.com/sebastian-s-beckmann/obs-mac-backgroundremoval)
(originally authored by Sebastian Beckmann). The original work is unchanged in
spirit; this fork adds crash- and stability-focused fixes plus a
signed/notarized installer.

## [0.3.3] - 2026-06-18

Quality fix. The default segmentation quality is reverted to **Balanced**; the
0.3.2 default of Fast produced visibly rough matte edges on the composited
cut-out. The 0.3.2 downscale-before-readback optimisation is unchanged (Balanced
looks good with it).

### Changed

- **Default quality is `Balanced` again** (was `Fast` in 0.3.2). Fast's edges
  looked poor at the on-screen cut-out size. The Quality dropdown is unchanged —
  Accurate is available for maximum smoothness; Fast for the lightest machines.

## [0.3.2] - 2026-06-18

Performance release focused on reducing render-thread and memory load on
constrained Apple Silicon (e.g. A18 Pro / 8 GB), where the camera filter could
contribute to whole-output stalls during streaming. No change to the
segmentation model or quality-mode semantics.

### Changed

- **Downscale before segmentation + GPU readback.** The camera is now rendered
  to a small proxy (longest side ≤ 512 px) before the synchronous GPU→CPU
  staging readback, instead of staging the full source resolution. The cut-out
  is typically shown well under 512 px, so this is visually lossless while
  cutting per-cycle readback/`memcpy` bandwidth and memory by ~14–25×. The mask
  is sampled by normalized UV in `alpha_mask.effect`, so the smaller mask
  upscales smoothly.
- **Default quality is now `Fast`** (was `Balanced`) — Apple's streaming-tier
  recommendation; lower ANE/GPU load and mask staleness for a small streamed
  PIP. Existing scenes that never changed the setting pick this up on reload.

## [0.3.1] - 2026-06-16

Crash & stability release. The plugin previously crashed OBS during normal use;
a focused audit of `src/plugin-main.m` and `src/plugin-support.c.in` identified
two reliably-triggerable crash bugs plus a cluster of high/medium defects. All
confirmed defects are addressed in this release. No new features were added and
the segmentation model and quality-mode semantics are unchanged.

### Fixed

- **Teardown use-after-free (critical):** `vision_destroy` now sets an atomic
  `destroyed` flag and drains the background Vision serial queue
  (`dispatch_sync`) before freeing the filter, so an in-flight inference block
  can no longer dereference freed memory. The previously-leaked `request`,
  `mask_queue`, `pixelBufferOut`, and `pixelBufferMutex` are now released on
  teardown (manual-reference-counting leak fixes).
- **Use-after-unmap (critical):** input pixels are now copied (row-by-row,
  respecting stride) into an owned `CVPixelBuffer` while the staging surface is
  still mapped, instead of wrapping the soon-to-be-unmapped staging pointer.
  The owned buffer is released on every code path (create-failure,
  single-flight race-loss, destroyed early-return, normal completion).
- **Unbounded async backlog (high):** a single-flight atomic guard bounds
  outstanding Vision requests to at most one; frames arriving while a request is
  in flight are dropped (bounded mask staleness is acceptable, and preferable to
  growing memory and latency).
- **Zero-size source (high):** `vision_render` now skips the frame when the
  source width or height is 0, avoiding zero-dimension staging surfaces and
  pixel buffers.
- **Data race on `pixelBufferOut` (high):** all reads and writes of
  `pixelBufferOut` are now serialized under the pixel-buffer mutex; the
  quality level and threshold are snapshotted by value on the graphics thread.
- **Unchecked return values / fail-safe (high):** creation and lock calls
  (`gs_effect_create_from_file`, `gs_stagesurface_create`,
  `CVPixelBufferCreate`, `CVPixelBufferLockBaseAddress`) are checked; on failure
  the filter logs and degrades gracefully instead of dereferencing NULL/garbage.
  A NULL effect now fails `vision_create` cleanly rather than crashing later.
- **Vision errors & empty results (high):** `performRequests:error:` is now
  checked, and empty results are guarded; on a transient miss the last good
  mask is kept rather than flashing the background back in. Failures are logged.
- **`obs_log` buffer off-by-one (medium):** fixed the log-prefix buffer sizing
  in `plugin-support.c.in` so long format strings are no longer truncated.

### Changed

- **Installer install path:** the `.pkg` now installs per-user to
  `~/Library/Application Support/obs-studio/plugins` (a directory OBS reliably
  scans) with no administrator prompt, fixing the previous payload-vs-domain
  mismatch.
- **Signed & notarized:** the release `.pkg` is signed with a Developer ID
  Installer certificate, the bundle with a Developer ID Application certificate
  (hardened runtime, no entitlements), and the package is notarized by Apple and
  stapled — it installs on a clean Mac with no "Open Anyway" Gatekeeper override.

### Credits

Original plugin and all foundational work by **Sebastian Beckmann**
(Copyright (C) 2023-2024). Licensed under the GNU General Public License,
Version 2. See `LICENSE` and `NOTICE`.
