# Emulation Timing

## The Two Timing Models

### Stopwatch-Primary (Software Cores)

Used for SNES, Genesis, NES, etc. Measure elapsed time with a high-resolution timer, sleep/spin the remainder of the frame budget, let the audio buffer run slightly ahead.

`AudioPlayer.GetBufferedMs()` must use a **time-based estimate** (total samples enqueued minus playback time elapsed) rather than reading `BufferedWaveProvider.BufferedBytes`, which only decreases at WaveOut drain cadence.

### Audio-Drain (HW Cores)

Used for Dreamcast, GameCube, N64 (GL path). After each `retro_run()`, spin until `GetBufferedMs()` drops below the pre-fill target:

```csharp
while (audioPlayer.GetBufferedMs() > prefillMs &&
       frameTimer.Elapsed.TotalMilliseconds < targetFrameMs * 4)
    Thread.Sleep(1);
```

Because the audio buffer drains at real-time rate, waiting for N frames of audio to drain takes exactly N real frame-times — automatically correct for **any** frame rate. This handles 30fps titles without special-casing.

The `targetFrameMs * 4` cap handles silent scenes where no audio is produced.

## N64 Vulkan Timing

The Vulkan swapchain path for N64 uses audio-drain timing with relaxed thresholds:
- `prefillMs = 250` (vs 150 for GL)
- `lowWatermark = 120` (vs 80)
- `backpressureMs = 500` (vs 300)
- `AudioPlayer.DesiredLatencyMs = 200` (vs 120)

The GPU presentation is self-throttling via swapchain vsync, so the audio timing is less critical for frame pacing — it mainly prevents buffer underrun.

## The 48fps Bug

N64 emulation ran at a locked **48fps on a 144Hz monitor** despite full-speed core execution. Root cause: an audio-driven timing loop waited for the WaveOut buffer to drain. On Windows, `WaveOut` drains in steps synchronized to the DWM compositor rate (144Hz ÷ 3 = 48 drain steps/sec), capping emulation at 48fps.

The fix was switching software cores to Stopwatch-primary timing while keeping audio-drain timing only for HW cores that need it (where frame pacing naturally varies).
