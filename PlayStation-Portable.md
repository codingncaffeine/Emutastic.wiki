# PlayStation Portable (PPSSPP)

## Teardown

The OpenGL `context_destroy` callback is **skipped** on window close. Calling it crashes the libretro PPSSPP core — its GPU thread is still running cleanup and the callback interferes with that process.

The cleanup sequence:
1. `retro_unload_game` — PPSSPP's GPU thread self-cleans after this
2. Skip `context_destroy`
3. Extended quarantine period (3–4 seconds) before `wglDeleteContext` — PPSSPP's GPU thread takes longer to fully exit than other cores
