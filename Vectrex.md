# Vectrex (vecx)

The vecx core uses hardware OpenGL rendering with some non-obvious frontend requirements.

## FBO Must Be Sized Before context_reset

`SET_HW_RENDER` fires during `retro_load_game` with no geometry information — the frontend creates a placeholder FBO (e.g. 640x480). The core later reports true geometry via `retro_get_system_av_info`. If `context_reset` is called while the FBO is still at 640x480, the core locks onto those dimensions — permanently clipping the frame.

**Fix:** After `retro_load_game` returns, resize the FBO to `max_width x max_height` from `retro_system_av_info` *before* calling `context_reset`.

## Use Video Callback Dimensions, Not Full FBO

The FBO is square (e.g. 1024x1024 or 1080x1080) but the core renders to a portrait sub-region matching `vecx_res_hw` (e.g. 869x1080). Reading back the entire FBO via `glReadPixels` includes black columns on the right, shifting the game left.

**Fix:** Use `width` and `height` from the `retro_video_refresh_t` callback for `glReadPixels`. The core's `aspect_ratio` (~0.8049) is already baked into those dimensions.

## AR Correction for Readback HW Cores

Unlike Dolphin (which renders directly to a window), vecx uses `glReadPixels` into a CPU buffer displayed like a software frame. The aspect ratio correction (scale transform) must be applied the same way as for software cores — not skipped.

## Game Overlays

Vectrex games originally shipped with transparent plastic overlays on the CRT. The [libretro/overlay-borders](https://github.com/libretro/overlay-borders) repo provides 1080p PNG versions of 38 game overlays. These are rendered as a full-viewport transparent image on top of the game output.
