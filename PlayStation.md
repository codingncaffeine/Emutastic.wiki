# PlayStation 1

## Default Core: Beetle PSX HW

Emutastic ships **Beetle PSX HW** (`mednafen_psx_hw_libretro.dll`) as the default PS1 core. It's the hardware-accelerated sibling of the original Mednafen PSX (Beetle), built on the same accuracy foundation but with an OpenGL renderer that unlocks features the software core can't deliver:

- **Internal-resolution upscaling** (1× through 8×)
- **PGXP** — eliminates polygon jitter and texture warping (the canonical Crash Bandicoot / FF7-9 fix)
- **Dithering control** (off / 1×-only / always)
- **MSAA** anti-aliasing
- **Texture filtering** (bilinear, xBR, SABR)
- **Widescreen hacks** (compatible games only)

Save states round-trip across app launches reliably — no `SINGLE_SESSION` quirk like the Kronos Saturn issue.

## Renderer Backend

Beetle PSX HW supports two render backends — OpenGL and Vulkan. Emutastic uses **OpenGL** (`hardware_gl`). Don't switch to `hardware_vk` in the core options for now — Vulkan support for this core isn't currently working in Emutastic and produces a white screen. It's on the roadmap to revisit.

## Default Look = Native PSX

Out of the box Emutastic configures only the **renderer = hardware_gl** option. Everything else stays at the core's defaults: 1× internal resolution, PGXP off, no dithering changes. This matches what real PS1 hardware looks like — pixelated, slightly warpy polygons, dithered transparencies.

If you want the upscaled-PSX look, change these in **Preferences → Cores → Mednafen PSX HW Options** (or per-game via the in-game menu):

| Option | Native | Upscaled (suggested) |
|---|---|---|
| `beetle_psx_hw_internal_gpu_resolution` | `1x(native)` | `4x` (sweet spot) or `8x` |
| `beetle_psx_hw_pgxp_mode` | `disabled` | `memory only` |
| `beetle_psx_hw_pgxp_vertex_cache` | `disabled` | `enabled` |
| `beetle_psx_hw_filter` | `nearest` | `SABR` or `xBR` |
| `beetle_psx_hw_msaa` | `1x(default)` | `4x` |

8× internal resolution is GPU-heavy for marginal visual gain over 4× on most titles. Crash 2/3, FF7-9 field maps, and SOTN's room transitions are the canonical "PGXP transforms the look" demos.

## Alternative

If you prefer pixel-accurate native rendering or hit a HW-renderer edge case, Emutastic also ships **Beetle PSX (software)** — `mednafen_psx_libretro.dll`. Same accuracy as HW, native-resolution only, no PGXP. Switch via **Preferences → Cores → PS1**, or per-game using the Cores override.

## BIOS Files

Same BIOS for every PS1 core — Emutastic's BIOS resolver finds the matching one:

- `scph5500.bin` — NTSC-J
- `scph5501.bin` — NTSC-U
- `scph5502.bin` — PAL

Region detection comes from the No-Intro filename suffix (`(USA)`, `(Japan)`, `(Europe)`, etc.) — the right BIOS is selected per game without manual configuration.

## Save State Compatibility Across Cores

Save states are **not portable between cores**. A state saved on Beetle PSX HW cannot be loaded on Beetle PSX (software) and vice versa — the snapshot format is core-specific. If you switch the PS1 core for a game your existing states for that game become unreadable from the new core (the files stay on disk; clicking them shows "Failed to load").

## Multi-Disc Games

Drop a folder of `(Disc 1).cue / (Disc 2).cue / ...` and Emutastic auto-bundles them into a single `.m3u` library entry. In-game disk swap defaults to **L3 + Start**. See [[Disk Swapping]] for the full per-console behavior — Beetle PSX HW (and SW) both correctly handle the deferred-insert timing required for the CD audio engine to spin down between discs.
