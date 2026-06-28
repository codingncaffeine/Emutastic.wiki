# Tiger Game.com (Tigerbyte)

The Tiger Game.com (1997) runs in Emutastic via **Tigerbyte** — our own from-scratch
libretro core, written specifically for this machine. The Game.com is barely documented
and was never well emulated, so the core is a ground-up reverse-engineering effort; full
hardware notes live in the [Tigerbyte wiki](https://github.com/codingncaffeine/Tigerbyte/wiki).

## The Core

Tigerbyte is built in-house rather than wrapping an existing emulator. The CPU is validated
instruction-for-instruction against a reference, the system shell boots and renders, and the
core runs through the standard libretro ABI like any other. Grab it from **Preferences →
Cores** (it downloads alongside the other cores).

## BIOS

The Game.com boots from its original **system ROM images** — a small internal boot ROM and a
larger external kernel ROM. These are copyrighted and not distributed; place your own copies
in the system folder as `internal.bin` and `external.bin`. Without them the core shows a
"missing system ROMs" message and won't start.

## ROM Format

Cartridge dumps use `.tgc` (or `.bin`) — raw images, no header. The retail library is small
(around twenty titles), so a complete set is tiny.

## Controls

The Game.com has a d-pad, four face buttons (A/B/C/D), and three function keys:

| Game.com | RetroPad |
|---|---|
| D-pad | D-pad |
| A / B / C / D | B / A / Y / X |
| Menu | Start |
| Pause | Select |
| Sound | L |

## The touchscreen

The Game.com's defining feature is its resistive **touchscreen + stylus**. Tigerbyte exposes
it as a standard pointer device, so it just works with a mouse on desktop — and on a phone,
**your finger is the stylus, directly on the screen**, which is arguably the most authentic
way the machine has ever been playable. The boot menu and several titles are touch-driven;
you select a cartridge from the shell to launch it, exactly as on hardware.

## Status

Early but real: the system shell boots and renders, input (buttons + touch) is wired, and
sound is generated. Sound fidelity and per-title polish are ongoing. See the
[Tigerbyte wiki](https://github.com/codingncaffeine/Tigerbyte/wiki) for the hardware deep-dive.
