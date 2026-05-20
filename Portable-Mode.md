# Portable Mode

Emutastic supports a fully portable install — useful for USB sticks, sync folders (Dropbox / OneDrive / Syncthing), running multiple isolated profiles from the same .exe, or just keeping everything self-contained instead of scattering data across `%AppData%`.

The portable install is **truly portable**: take the entire app folder to a USB stick, plug it into any Windows PC, and it runs as-is. Drive letters don't matter (E: on one PC, F: on another); ROMs you import auto-copy onto the USB so they travel with you; cores download into the data folder so a different PC doesn't need to redownload anything.

## Enable

Either trigger works (both are opt-in):

1. **Marker file** — drop a zero-byte file named `portable.txt` into the same folder as `Emutastic.exe`, then launch.
2. **CLI flag** — launch with `--portable` on the command line: `Emutastic.exe --portable`. Useful for a desktop shortcut or a launcher script when you don't want to leave a marker file in the install folder.

That's it. Both the config file and the data root get redirected to a `PortableData/` subfolder beside the .exe. `%AppData%` is never touched, and the first-run "choose data folder" prompt is skipped.

## What lives where

Everything Emutastic needs at runtime lives inside the install folder:

```
Emutastic.exe
*.dll                 (.NET runtime + dependencies, ships with the build)
portable.txt          (empty marker — opt-in only)
PortableData\
    config.json       (everything that would normally live in %AppData%)
    library.db
    Cores\            (libretro core .dlls — moved here from [exe]/Cores/ in v1.3.3+)
    Native\           (user-downloaded SDL3.dll and ffmpeg.exe — moved here in v1.4.6+)
    DATs\             (Redump/No-Intro DATs for CHD identification — moved here in v1.4.6+)
    Roms\             (ROMs auto-copied here on import in portable mode)
    System\           (BIOS files)
    BatterySaves\
    Save States\
    Screenshots\
    Recordings\
    Snaps\
    Artwork\
    BoxArt3D\
    ss2d\
    Themes\
    Cheats\
    CheatsDatabase\
    CoreOptions\
    ExtractedRoms\    (ZIP imports get extracted here)
    Logs\
    Overlays\
```

## Moving between PCs

Move (or copy) the **entire Emutastic folder** to your USB stick, then plug into a different Windows PC and run `Emutastic.exe` from the USB. No setup, no config changes — your library, saves, cores, and ROMs come along automatically.

How drive-letter independence works: filesystem paths under `PortableData/` are stored in the database as relative paths (e.g. `Roms\NES\zelda.smc`) instead of absolute paths with drive letters. The .exe resolves them against its own location at runtime, so `E:\Emutastic\PortableData\Roms\NES\zelda.smc` on PC A becomes `F:\Emutastic\PortableData\Roms\NES\zelda.smc` on PC B with no DB changes needed.

## ROM import behaviour

In portable mode, every ROM you import gets **automatically copied** into `PortableData\Roms\<Console>\`, regardless of how Preferences → Library is configured and regardless of where the source file lives. The `CopyToLibrary` setting and `LibraryPath` setting are ignored — portable mode wins, because a ROM outside the portable folder defeats the whole point. The source can be on the USB, a fixed `C:\` drive, a network share, anywhere readable at import time; the copy lands in `PortableData` and the database stores a relative path. ZIP imports continue to extract into `PortableData\ExtractedRoms\<Console>\` as before.

If the copy fails (permission denied, disk full, antivirus lock), the import is skipped with a visible warning rather than silently importing the unportable source path. Retry after fixing the underlying problem.

> **Note on disk usage**: this means a ROM that already lives on the USB stick (e.g. at `D:\my-rom-collection\`) gets duplicated into `PortableData\Roms\` rather than referenced in place. That keeps the rule simple — "everything Emutastic uses lives inside `PortableData/`" — at the cost of some duplicated bytes on the USB. A future release may add same-volume relative-path support so on-USB collections aren't duplicated; for now, the guarantee is that nothing the app touches escapes `PortableData/`.

> **Important — enable portable mode BEFORE importing ROMs.** ROMs imported while running in normal mode stay at their original location, and the database stores the absolute path to wherever you grabbed them from. Switching to portable mode afterwards does NOT reach back to copy those ROMs into `PortableData`. If you've already been using Emutastic in normal mode and want to go portable, the cleanest path is: enable portable mode first (drop `portable.txt`, launch once), then re-import your ROM folder. The portable launch will copy each ROM into `PortableData` and the library will travel with the USB from there on.

## Migrating from earlier portable installs

If you set up portable mode in a version prior to v1.3.3, your cores were at `[exe]/Cores/` and ROM paths in the database were stored as absolute paths with drive letters. The first launch on v1.3.3 silently:

1. Moves any `.dll` files from `[exe]/Cores/` into `PortableData\Cores\` (a small splash appears if there's >100 MB to move on slow USB media).
2. Rewrites database paths under `PortableData/` to relative form so future drive-letter changes don't break them.

**v1.4.6 adds a third migration step**: SDL3.dll, ffmpeg.exe, and the `DATs/` folder used to live next to the .exe and got lost whenever you copied just `PortableData/` between versions. They now live inside `PortableData/Native/` and `PortableData/DATs/`. The first launch on v1.4.6 scans the .exe folder and the Windows UAC VirtualStore mirror, and moves any pre-existing copies into the new layout so you don't have to re-download anything.

All migrations are idempotent — running them again does nothing once the install has been migrated.

## Disable

Delete `portable.txt`. The next launch reads `%AppData%` like a normal install.

Your `PortableData/` folder is left untouched on disk — Emutastic just stops looking at it. If you want to switch back to portable later, drop the marker back in and your data is right there. To reclaim the space, delete the folder manually.

## Caveats

- **Marker location is strict** — `portable.txt` must sit in the same directory as `Emutastic.exe`, not inside a subfolder.
- **Folder must be writable** — running from a read-only location (CD/DVD, locked network share) silently falls back to `%AppData%` mode.
- **Single-instance mutex is global** — if you run the portable build while an installed copy is also running (or vice versa), launching the second one just brings the first to the foreground rather than starting a fresh process. Close one before launching the other if you want both.
- **Dev workflow unaffected** — there's no `portable.txt` in the source tree, so debug/release builds default to the standard `%AppData%` (or your configured custom data folder).
