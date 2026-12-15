# GBARecompX

[![ci](https://github.com/james2doyle/gbarecompx/actions/workflows/ci.yml/badge.svg)](https://github.com/james2doyle/gbarecompx/actions/workflows/ci.yml)

Static recompilation of Game Boy Advance games to native code: the game's
actual ARM instructions — and its BIOS — are compiled once, ahead of time,
and executed directly on your machine. No interpreter in the hot path, no
high-level approximations: the game runs its own real code, at full speed,
on desktop and Android.

This tree is the actively developed fork of
[mstan/gbarecomp](https://github.com/mstan/gbarecomp) that powers the
Final Fantasy Tactics Advance recompilation. It is noncommercial and
inherits upstream's license terms (see [License](#license)).

## Why it is valuable

- **The real code, really executed.** Every guest function the game runs
  is lowered from the actual ROM bytes; the GBA BIOS is recompiled and
  dispatched the same way — SWIs and IRQs included. There is no
  hand-written BIOS shortcut hiding under the accuracy.
- **Included clean-room BIOS.** The default launch BIOS is **emibios**, a
  clean-room GBA BIOS reimplementation (LGPL-3.0-or-later) that consumer
  games ship with their build — so a game boots with no copyrighted
  Nintendo dump anywhere. A retail dump remains an accepted alternative
  for reference and verification work.
- **Honest about what it doesn't know.** Code the compiler cannot lower
  yet aborts loudly instead of guessing. Code the game executes beyond
  the precompiled set self-heals: an interpreter bridge runs it and
  recompiles it on the fly, loudly, so coverage is always a measured
  fact — never an assumption.
- **Verified, not assumed.** A lockstep mGBA oracle runs the same ROM
  and the framework diffs machine state frame by frame and cycle by
  cycle. Attract-mode golden hashes, widescreen smoke fixtures, and
  strict replay routes pin every executed path; CI runs the full gate on
  every push.
- **Enhancements without behavior change.** Widescreen view modes
  (native, adaptive, fixed 16:9), a present-time shader stack — sharp
  scaling, MMPX edge smoothing, pixel grid + opacity, LCD subpixel
  grille, ghosting, boost, dither, deband — an in-game settings menu
  that persists per game, fast-forward and rewind assist, and a
  mod-package loader — all opt-in and safe to the frame hashes by
  construction.
- **A real player experience.** A **raygui pre-boot launcher** fronts the
  game on desktop: Play, select a ROM (drag-and-drop or the native file
  dialog), first-boot picking, gamepad navigation, optional box art. In
  game, the settings overlay carries the view modes, the shader stack,
  audio, haptics and assist toggles — all persisted. (On Android the platform's own setup
  activity is the pre-boot surface; the launch screen is desktop-only.)
- **Controllers on Android, without patching raylib.** A glue-level input
  capture trusts the keycode, not the per-event source bits — devices
  that flag gamepad buttons as keyboard events (raylib #5387's class)
  keep full controller support, and the OS's KeyCharacterMap fallback
  synthesis (the device keymap turns an unhandled BUTTON_B into BACK —
  the classic "B opens the menu" plague) is consumed before it can fire.
  The pad's menu button or Y opens the settings overlay on every platform.
  **Fork-only, not in upstream gbarecomp:** the Android platform vibrator
  sink is wired too — one-shot pulses are attributed as media/game so OEM
  touch-haptics settings cannot drop them, and `host_primary_haptic` routes
  gameplay pulses to the last-used input modality (controller-motor routing
  is staged for the glue device-id phase). See
  [`docs/HAPTICS.md`](docs/HAPTICS.md).
- **Runs where players are.** raylib 6 on desktop with packaged releases
  (portable zip, static Windows executable, public Android APK, and a
  Steam Deck/Linux AppImage), and an Android scaffold with touch controls
  and a complete suspend/resume/relaunch lifecycle.

## What replaced upstream's SDL2 host and recomp-ui

Upstream hosted games through SDL2 and drove menus through recomp-ui (a
separate UI checkout with its own renderer and font stack). Both are gone
here, replaced by lighter things the framework owns outright.

**SDL2 host → the raylib window backend:**

| Capability | The SDL2 era | The raylib era |
|---|---|---|
| Host layer | SDL2 window/audio/input glue; SDL2 dev packages on every build machine | One backend-neutral seam; raylib 6 fetched by CMake at configure time; no system GUI packages anywhere |
| Display effects | CPU blits; CRT-style filters at best | GPU-side present chain: MMPX 2× edge-directed smoothing (palette-exact), sharp prescale+bilinear for fractional scales, LCD subpixel grille and pixel-border grid (one shared mask pass, scale-aware, anti-aliased), Bayer dither against BGR555 banding, adaptive deband, ghosting — each an independent toggle, off by default, invisible to frame hashes |
| Headless / CI | A display server required for anything visual | Software-GL headless tier: present/readback with no display server at all |
| Android | The SDLActivity shell and its class-loader quirks | A direct NativeActivity scaffold: touch controls, suspend/resume, no SDL |
| Contracts | Discovered by absence of effect | Capabilities, errors and threading are contracts in one interface |

**recomp-ui → the raygui launcher + the in-game menu:**

| Capability | The recomp-ui era | The raygui era |
|---|---|---|
| Footprint | A separate UI submodule; SDL2, freetype and harfbuzz cross-compiled for every platform; its own renderer to keep in sync | One raygui header (zlib) + tinyfiledialogs for native dialogs; everything links into the single game binary |
| Pre-boot experience | None — CLI flags or a config file | A launch screen: Play, select ROM (drag-and-drop included), first-boot picker, gamepad navigation, optional box art |
| In-game settings | The recomp-ui menu surface, carried per backend | The framework's own generic menu: every row applied live and persisted per game, including the widescreen View modes |
| Mods surface | recomp-ui's Mods UI | The launcher-seam option surface, hidden unless the game supplies a catalog |

## The present-time shader stack

Between the emulated framebuffer and the window, the raylib backend
composes an opt-in chain of GPU passes — each a settings toggle, off by
default, ordered so the structural work happens first and the display
masks last (MMPX → sharp prescale → deband → dither → LCD):

| Toggle | What it does | Engages |
|---|---|---|
| **Edge smoothing** | MMPX (McGuire & Gagiu, JCGT 2021): a 2× edge-directed prepass that rebuilds diagonals, intersections and corners while preserving the palette exactly — every output pixel is a source pixel, no blends, so hand-dithered gradients pass through as content. Differentially tested byte-for-byte against the algorithm's MIT reference implementation (see `THIRD_PARTY_ATTRIBUTION.md`). | Display ≥ 2×; inert below |
| **Sharp scaling** | At fractional integer-scaler layouts the frame is prescaled to the nearest whole multiple and finished with bilinear, so every game pixel occupies an equal on-screen width — the uneven texel alternation a fractional blit produces above ~3× is what this removes. | Fractional layouts only; exact integer scales are inert by design |
| **Pixel grid** + **Grid opacity** | A ~1-screen-pixel dark line on every game-pixel boundary, anti-aliased and scale-aware — a port of LADXHD's PixelGrid, composed onto the shared LCD program as a second mask rather than a second pass. | Scale ≥ 2 |
| **LCD** | The subpixel grille, one cell per game pixel, the same shared mask pass — **Pixel grid** composes with it into a single draw. | As configured |
| **LCD boost / dither / deband / ghosting** | Panel color lift, Bayer dither against BGR555 banding, adaptive debanding, frame-blend ghosting. | As configured |

Everything is anchored in game-pixel space, so widescreen bars and
letterboxing never distort the masks; nothing touches the emulator's own
output — readback, frame diffs and golden hashes see the raw
framebuffer, by construction.

## How a consumer game uses it

A game repo pins this framework as a submodule and describes itself in a
small TOML config — identity pins and audit seeds, each with an evidence
note. It inherits the whole harness: the recompiler, the runtime host,
the verification oracle, the playtest→heal-loop tools, and the
regression gates. The FFTA recompilation is the reference consumer.

## Building and testing

Configure with CMake (raylib is fetched at configure time), build the
recompiler and the runtime, and run the CTest suite. The `docs/`
directory carries the deep material: architecture, the timing model, the
oracle protocol, multiplayer, mod packages,
[Android haptics](docs/HAPTICS.md) (fork-only), the accuracy burndown.
Desktop packaging (portable zip, Steam Deck AppImage, glibc floor) is
documented in [`packaging/README.md`](packaging/README.md); the reference
consumer owns the implementation.

### Four CI jobs, every push, all green or the release waits

- **stub** — raylib OFF: the seam compiles with no windowing system on
  the include path, and the pure-logic suites run (gamepad→GBA mapping,
  the Android keycode capture, the menu model, assist bindings…).
- **raylib** — raylib 6 fetched by pinned SHA: the full suite, then the
  whole thing AGAIN under Xvfb + Mesa llvmpipe, so the backend's contract
  suites take their full path — a real window, real GL — on a runner
  with no GPU.
- **guard** — source-shape guards with their own self-tests: structural
  invariants a compiler cannot see (the class of regression where a menu
  row silently vanishes behind a dead define).
- **headless** — PLATFORM_MEMORY + rlsw software GL: present, readback
  and lifecycle smoke with no X11 and no GL headers linked at all.

**86 tests in the display-free tier, 88 with raylib** — and the suite is
layered so each layer catches what the others structurally cannot:

1. **Pure functions.** The gamepad→GBA mapping, stick deadzones, the
   Android keycode/axis tables, the MMPX rule cascade — the last
   differentially tested byte-for-byte against the upstream C99
   reference over random images and structured patterns.
2. **A fake raylib API.** Every backend decision pinned at the call
   level — uniform uploads, program lifecycle, present-chain ordering,
   config-enabled lazy compiles — deterministic and driver-independent.
   No GL is involved, so these cannot flake.
3. **The real framebuffer.** The present test opens a real GL context
   and reads actual pixels: the sharp prescale changes ~70% of layout
   pixels at a fractional layout and is pixel-identical at an exact
   integer one (the designed inertness); the LCD mask equals the CPU
   mirror, only ever multiplies downward, and never touches the
   letterbox.

The real-GL layer carries its own environment guardrails, learned the
hard way: a **readback-liveness gate** (different frames must read
differently — Mesa llvmpipe once made stale reads look like a dead
toggle), a **settle pass** after every window resize, and diff counts
printed on every run. Tests that depend on the renderer verify the
renderer first.

Tests are config-adaptive where the truth is: the backend factory must
return the product backend with raylib ON and `nullptr` without it — one
suite pinning both halves of the selection contract in both CI
personalities.

## License

This fork is distributed under the **PolyForm Noncommercial License
1.0.0** — noncommercial use only; see [`LICENSE`](LICENSE). Fork
modifications are under the same terms. Nintendo GBA BIOS images, game
ROMs, saves, and extracted game assets remain copyrighted by their
respective owners and are not distributed by this project. Component
credits and licenses: `THIRD_PARTY_ATTRIBUTION.md`.
