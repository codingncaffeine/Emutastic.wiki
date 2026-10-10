# Hardcore Compliance

This page tracks how Emutastic implements every item in [RetroAchievements' hardcore-mode compliance requirements](https://docs.retroachievements.org/general/hardcore-compliance-requirements.html). Sections below mirror RA's own structure (A–H) and address each bullet on the official list.

**Status**: Re-audited October 10, 2026 against the current text of RA's page (unchanged since June 30, 2026, when RA renamed "Softcore" to "Casual"; last substantive change April 9, 2026; this page and the app follow the Casual wording). The formal application was submitted on October 9, 2026 and is awaiting RA's review. The current release is v1.9.1. This re-audit found two gaps in it, both fixed in the repository and shipping in v1.9.2: the Windows disc-swap chord now hands every inserted disc to rcheevos for verification (it had swapped without that check since the chord shipped in May 2026, and the September 23 audit wrongly recorded that the Windows build had no swap control), and core options that switch on a core's own cheat engine (Dolphin, PPSSPP, MAME, MAME 2003-Plus, FBNeo) are locked for the length of a hardcore session. Until v1.9.2 ships, a v1.9.1 hardcore session can still swap discs without rcheevos' check and can still reach a core's internal cheat option through Preferences → Core Options; the frontend's own cheat system and save-state loading have been blocked in every release since v1.6.5. The September 23 re-audit's items (the achievement runtime resets with the game; rcheevos 12.5.0) shipped in v1.8.10. Optional items are tracked at the bottom.

---

## A. RetroAchievements Features

> *User must be able to conveniently access the list of achievements within the emulator.*

✅ The achievements list for the active game appears on the game detail card, accessible from the library by clicking any title. A dedicated Achievements tab in the main window shows account-wide stats, recent unlocks, the trophy case, library spotlight, community pulse, top-10 leaderboard, and a year-view heatmap.

**Code reference:** Game-detail RA section — [`GameDetailWindow.xaml`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Views/GameDetailWindow.xaml) (`RASection`) and [`GameDetailWindows.xaml.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Views/GameDetailWindows.xaml.cs). Achievements tab — [`MainWindow.xaml`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/MainWindow.xaml) (`TabAchievements`).

> *Triggers must evaluate correctly. Measured and Trigger flags must work properly.*

✅ Trigger evaluation is fully delegated to the rcheevos `rc_client` C library, which is the upstream reference implementation (12.5.0 since v1.8.10). Frontend exposes the standard libretro `RETRO_MEMORY_*` regions, with pointers cached before `rc_client_begin_identify_and_load_game` so address validation succeeds during load. A game reset resets the runtime too (`rc_client_reset` runs alongside `retro_reset`, from the overlay's Reset button and when rcheevos itself requests one), so hit counts and active leaderboard attempts never carry across a reset.

**Code reference:** P/Invoke layer — [`RcheevosInterop.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Services/RcheevosInterop.cs). `rc_client` wrapper — [`RetroAchievementsClient.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Services/RetroAchievementsClient.cs) (`CacheMemoryRegions`, `OnReadMemory`, `LoadGame`).

> *Both flags must be visible in the achievement list as well as displayed during gameplay when appropriate conditions are met.*

✅ The detail card's "Coming up" section surfaces in-progress measured achievements with live progress text (e.g. "3 of 5") sourced from `RC_CLIENT_EVENT_ACHIEVEMENT_PROGRESS_INDICATOR_UPDATE`. In-game progress events are captured per session and persisted for display on the next library visit.

**Code reference:** Live progress capture — [`RetroAchievementsClient.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Services/RetroAchievementsClient.cs) (`GetLiveProgressSnapshot`, progress-update event handler). Detail-card display — [`GameDetailWindows.xaml.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Views/GameDetailWindows.xaml.cs) (`BuildComingUp`).

> *Rich Presence and Leaderboards: Must function correctly.*

✅ Both flow through rcheevos. Rich Presence string is captured per session; leaderboard submissions fire on the standard `RC_CLIENT_EVENT_LEADERBOARD_*` event chain. Neither is suppressed in hardcore.

**Code reference:** Toast handlers and event subscription — [`EmulatorWindow.xaml.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Views/EmulatorWindow.xaml.cs) (`InitRetroAchievements`, `_raClient.AchievementTriggered`, `_raClient.GameCompleted`).

> *Unlocks created while offline must be securely cached and sync to RetroAchievements when connectivity returns.*

✅ rcheevos manages the unlock queue and resync internally. The frontend does not intervene.

**Code reference:** Upstream rcheevos source at [github.com/RetroAchievements/rcheevos](https://github.com/RetroAchievements/rcheevos). Frontend exposes no override.

> *Hit counts should be stored in save states (highly recommended, not strictly required).*

✅ Met. The save-state save path pairs each `.state` file with a `.cheevos` side-car containing the rcheevos runtime blob from `rc_client_serialize_progress_sized`. On load, the side-car is read after a successful `retro_unserialize` and applied via `rc_client_deserialize_progress_sized`, restoring achievement hit counts and measured-progress trackers to where they were at save time. Older `.state` files without a paired side-car load successfully with current rcheevos state left untouched (no regression). End-to-end round-trip verified using Pac-Man (NES) achievement "Cherry Picker" (eat a cherry twice — HitCount-tracked in rcheevos, since NES Pac-Man maintains no cumulative cherry counter in RAM): ate first cherry, saved state, closed the application completely, relaunched, loaded the state, ate one more cherry, achievement triggered — confirming the HitCount of 1 survived the cross-launch round-trip.

**Code reference:** Serialize / deserialize wrappers — [`RetroAchievementsClient.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Services/RetroAchievementsClient.cs) (`SerializeProgress`, `DeserializeProgress`). Side-car write — [`EmulatorWindow.xaml.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Views/EmulatorWindow.xaml.cs) (`FinalizeSave`). Side-car read + apply — same file (`RequestLoad` and `ExecuteLoadOnEmuThread`).

> *If you ship a Windows version of the emulator, please investigate adding RAIntegration DLL support.*

➖ Not implemented. RAIntegration is the achievement-author toolkit (set design and debugging). RA lists it as optional, with a stated consequence: an emulator without it gets an info blurb on RA's Downloads page and its players see a warning when opening tickets. Emutastic accepts that consequence for now; adding the DLL bridge is tracked under Residual items.

> *Save files should use standard formats compatible with other emulators of the same system.*

✅ SRAM is read from the libretro `RETRO_MEMORY_SAVE_RAM` region and written back as a plain `.srm` file. Save states are the per-core libretro serialized format. Both are compatible with any other libretro frontend using the same core.

**Code reference:** SRAM read/write — [`EmulatorWindow.xaml.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Views/EmulatorWindow.xaml.cs) (`GetSaveRam`, `LoadSaveRam`, `_srmPath`). Save state pipeline — same file (`RequestSave`, `RequestLoad`, `_core.SaveState`, `_core.LoadState`).

---

## B. Hardcore Rules Enforcement

> *Cheats are disabled in hardcore, including: Built-in cheat engines, Mountable cheat devices (GameShark, Game Genie, etc.), External cheat files not used for minor QoL improvements.*

✅ All three categories are blocked.

* **Built-in cheat engine (the frontend's)**: Emutastic's cheats system funnels every apply path through `ApplyAllCheats`, which short-circuits when hardcore is active. `_frontendArCheats` is forced empty, making the per-frame Action Replay write path a no-op. The in-game Cheats menu button is hidden from the HUD.
* **Built-in cheat engines (the cores' own)**: several cores run a cheat engine of their own, switched on through a core option that the libretro cheat API never sees — Dolphin's `dolphin_cheats_enabled` (Gecko / Action Replay codes from the game's INI), PPSSPP's `ppsspp_cheats` (CWCheat), MAME's `mame_cheats_enable` (the cheat.7z collection), MAME 2003-Plus's `mame2003-plus_cheat_input_ports` (the IPF_CHEAT "fake dip switch" ports) and FBNeo's one-option-per-cheat `fbneo-cheat-…` entries. Since v1.9.2 a hardcore session serves each of these its disabled value (the core's default when it lists no "disabled"), whatever Preferences → Core Options holds. The decision is taken before the core loads, so it already applies when the core reads its options in `retro_load_game`; the player sees "Cheat options are disabled in hardcore mode" once, and the saved choice comes back in casual. RetroArch does not lock these; RA's rule covers built-in cheat engines, so Emutastic does.
* **Mountable cheat devices**: No GameShark / Game Genie / Pro Action Replay device emulation is shipped. Cheat *codes* are applied via the libretro `retro_cheat_set` interface, which the same gate blocks.
* **External cheat files**: Cheats are stored as per-game JSON; the gate above prevents them from being read into core RAM in hardcore. The one cheats path the frontend cannot gate directly is PPSSPP's `cheats/<DiscID>.ini`, which the PPSSPP core reads itself, and libretro has no environment callback for the frontend to signal hardcore state. Emutastic therefore **refuses hardcore mode on the PlayStation Portable system entirely** — launching a PSP game while hardcore is enabled drops to casual for that session with a transient message explaining why. Achievements still track, just on the casual leaderboard. The `ppsspp_cheats` lock above is a second line of defence; the refusal stays until upstream PPSSPP is hardcore-aware in libretro mode.
* **Enhancement packs that patch the ROM**: a Mesen HD pack whose `hires.txt` carries a `<patch>` tag makes the core patch the ROM at load, so rcheevos would have hashed the clean file while modified code runs. Such a launch is demoted to casual for the session; setting the pack to None restores hardcore on the next launch. ROM hacks proper are identified by their patched bytes (see [[ROM Hacks|ROM-Hacks]]), so they earn on their own sets or show as unsupported, never against the base game.
* **Turbo (autofire) buttons** are an input-side convenience and stay available, as they do in RetroArch's hardcore mode.

**Code reference:** Launch decision (PSP and ROM-patch demotions) — [`HardcoreLaunchPolicy.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Services/HardcoreLaunchPolicy.cs) (`Evaluate`, `DemotionMessage`), taken in [`EmulatorWindow.xaml.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Views/EmulatorWindow.xaml.cs) (`DecideHardcoreForLaunch`, before `_core.LoadGame`; consumed by `InitRetroAchievements`). Core-option lock — same two files (`IsCheatCoreOption`, `LockedValue`; the `RETRO_ENVIRONMENT_GET_VARIABLE` case in `OnEnvironment`). ROM-patch detection — [`HdPackService.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Services/HdPackService.cs) (`ActiveModHasRomPatch`).

**Code reference:** Chokepoint gate — [`EmulatorWindow.xaml.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Views/EmulatorWindow.xaml.cs) (`ApplyAllCheats`). All callers route through it: launch-time apply, post-state-load re-apply, `ExecuteCheatsApplyOnEmuThread`, in-game editor save. Per-frame AR write — same file (`ApplyFrontendArToRam`, early-returns when `_frontendArCheats` is empty). Cheat-support classification — [`CheatSupport.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Services/CheatSupport.cs).

> *Rewind is disabled in hardcore.*

✅ Emutastic does not implement rewind. A `RewindEnabled` config field exists as a placeholder but is not wired to any runtime code — there is no rewind buffer, no rewind hotkey, no rewind UI. The same goes for `FastForwardEnabled` / `FastForwardSpeed`: placeholders with no readers, so there is no fast-forward either.

**Code reference:** Dead fields — [`ConfigurationModels.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Configuration/ConfigurationModels.cs) (`RewindEnabled`, `RewindBufferSize`, `FastForwardEnabled`, `FastForwardSpeed`). Search the repo for any of them to confirm no consumers exist.

> *Slowdown and frame advance are disabled in hardcore.*

✅ Emutastic implements neither slow-motion / variable-speed playback nor frame-by-frame stepping. The emulation loop runs at the core's native FPS and is audio-driven.

**Code reference:** Emulation loop — [`EmulatorWindow.xaml.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Views/EmulatorWindow.xaml.cs) (`EmulationLoop`). The frontend also always reports `false` to the libretro `RETRO_ENVIRONMENT_GET_FASTFORWARDING` query so cores can't optimize based on a non-existent state.

> *Loading save states is ALWAYS blocked in hardcore.*

✅ Gated at every entry point:

* F7 quick-load hotkey
* Load State button in the in-game status bar (also hidden from the HUD)
* In-game Save Menu "Load" rows
* Startup pending-load (when the user launches a game from a state file outside the emulator)

All paths funnel through `RequestLoad`, which short-circuits with a 4-second transient message in hardcore. State *creation* is left functional — RA permits creating save states in hardcore, only loading is prohibited.

**Code reference:** Chokepoint — [`EmulatorWindow.xaml.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Views/EmulatorWindow.xaml.cs) (`RequestLoad`). Startup pending-load — same file (`_pendingLoadStatePath` block in the startup flow). Defense-in-depth on the picker — `LoadStateBtn_Click`. HUD button hide — `ApplyHardcoreHudVisibility`.

> *Rich Presence and Leaderboards cannot be disabled in hardcore. Disabling leaderboard popups is okay to support for either mode.*

✅ Neither has a user-facing disable. Toast popups can be hidden but the underlying RA traffic is unaffected.

**Code reference:** No disable code exists. Toast wiring at [`EmulatorWindow.xaml.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Views/EmulatorWindow.xaml.cs) (`_raClient.AchievementTriggered`, `_raClient.GameCompleted`).

> *If the emulator supports a resume/quick resume feature, the resumed session must drop to Casual.*

➖ Not applicable. Emutastic does not implement "resume on launch" or "quick resume". Each launch is a fresh session.

> *Switching from casual to hardcore is not allowed mid-session. This action must result in a full reset of the game. Switching from hardcore to casual is allowed mid-session.*

✅ The hardcore setting is read exactly once per launch: `DecideHardcoreForLaunch` evaluates it before the core loads, `InitRetroAchievements` snapshots the result into `_raHardcoreActive` before the game runs its first frame, and nothing re-reads the setting during the session. Preferences *is* reachable while a game is running (the in-game overlay's Edit Controls button opens it, and the library window stays open behind the game), so the toggle can be flipped mid-session — but the running session keeps the mode it launched with. Turning hardcore on therefore never takes effect on a running game; it applies to the next launch, which is by construction a fresh session with a full game load. Turning it off mid-session likewise waits for the next launch, which is stricter than RA requires. The one mid-session change that can happen is downward: when rcheevos rejects a swapped disc it drops the session to casual itself, and `DropHardcoreForSession` makes the frontend follow (pill off, load gates relaxed), which RA's rule permits.

**Code reference:** Snapshot and helper — [`EmulatorWindow.xaml.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Views/EmulatorWindow.xaml.cs) (`_raHardcoreIntent` / `_raHardcoreActive` fields, `IsHardcoreActive()`, `DecideHardcoreForLaunch`, the snapshot assignment inside `InitRetroAchievements`, `DropHardcoreForSession`). Toggle UI — [`PreferencesWindow.xaml`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Views/PreferencesWindow.xaml) (`RAHardcoreToggle`).

> *Users should be allowed to create save states while in hardcore for debugging purposes, but those states cannot be loadable when hardcore mode is enabled.*

✅ Explicit design — save paths (F5, Save State button, in-game save menu) are untouched. Load paths (above) are blocked.

**Code reference:** Save chokepoint — [`EmulatorWindow.xaml.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Views/EmulatorWindow.xaml.cs) (`RequestSave`) — confirm absence of hardcore guard.

> *Memory editors, debuggers, and/or scripting/TAS/recorded input playback are strictly prohibited.*

✅ Emutastic ships none of these. There is no memory editor, hex viewer, RAM watch, debugger, scripting host, frame-by-frame TAS recorder, input-replay system, or save-and-replay UI.

**Code reference:** Verification by negative — search the [main repo](https://github.com/codingncaffeine/Emutastic) for `RamWatch`, `MemoryEditor`, `Debugger`, `TAS`, `InputReplay`, or `MovieRecord`. No matches.

**Disc swaps** (not a listed bullet, but the same integrity concern): every build has an in-game disc-swap chord (L3 + Start by default, rebindable — see [[Disk Swapping|Disk-Swapping]]). Since v1.9.2 the Windows chord does what the Linux and macOS chords have done since v1.8.10: it resolves the next disc from the launch playlist (`.m3u`), performs the swap, and hands that file to rcheevos through `rc_client_begin_identify_and_change_media`. rcheevos verifies the disc belongs to the loaded game and drops a hardcore session to casual itself when it is not recognised; the frontend then follows (`DropHardcoreForSession`: the HARDCORE pill goes away, the load gates relax to match, an on-screen line says why). A hardcore session that was not launched from an `.m3u` has no file to hand over, so the swap is refused with an on-screen message rather than continuing on unverified media; the same rule applies to the internal `SwapDisc(index)` helper. FDS side changes are not a media change (same disk image, an injected Disk Side Change input) and need no verification. In v1.9.1 and earlier the Windows chord swapped without the check; the September 23 audit recorded that the Windows build had no user-facing swap control, which was wrong — the chord has shipped since May 2026.

**Code reference:** Chord path — [`EmulatorWindow.xaml.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Views/EmulatorWindow.xaml.cs) (`PollDiskSwap` → `SwapToNextDisk`, `SwapDisc`, `RaChangeMedia`, `DropHardcoreForSession`). Playlist entry → file — [`DiscPlaylist.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Services/DiscPlaylist.cs) (`ResolveDiscPath`). rcheevos call — [`RetroAchievementsClient.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Services/RetroAchievementsClient.cs) (`ChangeMedia`) over [`RcheevosInterop.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Services/RcheevosInterop.cs) (`rc_client_begin_identify_and_change_media`, `RC_HARDCORE_DISABLED`).

---

## C. Identity and Integrity of the Client

> *Format: `EmulatorName/v1.0.0 (OSName 10.0) core_name/v0.5.0`*

Emutastic sends, on the rcheevos HTTP client (every login, identify, unlock and leaderboard request):

```
Emutastic/1.9.1 (Windows 11) mesen_libretro/0.9.9
```

and on the public Web API client, which is not tied to a running core:

```
Emutastic/1.9.1 (Windows 11)
```

All three segments of RA's format are present on gameplay traffic. The core segment is stamped from the loaded core's `retro_get_system_info()` name and version before the client's first request (`SetCoreContext`), and both tokens are sanitised so the header stays a valid product token (spaces and slashes become dashes).

**Code reference:** UA builder — [`EmutasticUserAgent.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Services/EmutasticUserAgent.cs) (`Build`). rcheevos HTTP client wiring — [`RetroAchievementsClient.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Services/RetroAchievementsClient.cs) (`CreateRcheevosHttp`). Web API HTTP client wiring — [`RetroAchievementsService.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Services/RetroAchievementsService.cs) (`BuildHttp`).

> *Segment A (Required): The emulator name and version. Versions must be numeric and incrementing, with the exception of an optional 'v' prefix.*

✅ Emutastic uses semantic versioning (1.9.1 as of this release), numeric and incrementing across every release tag. The Windows, Linux and macOS builds are one emulator to RA: all three identify as `Emutastic/` and, since September 23, 2026, share one version line (the Linux and macOS ports moved from their own 0.x numbering to 1.8.10 so the "numeric and incrementing" rule holds for the name as a whole). The three builds release independently, so their patch numbers can differ for a while (the Linux and macOS builds are at 1.9.2, Windows at 1.9.1, at the time of writing); each platform's own sequence only ever goes up. The OS segment tells the platforms apart.

> *Segment B (Optional): The operating system name and version.*

✅ Reported as `Windows 10` or `Windows 11` based on the OS build number (build ≥ 22000 reports as Windows 11). The Linux and macOS builds report their distribution or OS name in the same position.

> *Segment C (Optional but strongly advised): The core name and version. Versions should ideally be numeric or follow semver conventions.*

✅ Per-core version is appended when the active core exposes it through `retro_get_system_info().library_version`. Cores without a version string are reported by name only.

> *Emulators discovered to have previously identified as another client (intentionally or not) must disclose this when applying for compliance.*

➖ Not applicable. Emutastic has never identified as another client. The User-Agent prefix has been `Emutastic/` from the first commit that wired up an HTTP path to RA.

---

## D. Eligibility Timeline

> *The emulator, or the parent emulator it is forked from, must have been publicly available for at least 6 months before it will be considered for hardcore compliance approval.*

⏳ Submitted, awaiting RA's review. Emutastic is an original codebase, not a fork. First public release: April 14, 2026; six months of public availability: October 14, 2026. The formal application was submitted on October 9, 2026.

The Linux and macOS builds are ports of this codebase under the same name and User-Agent, first published June 9, 2026 and June 30, 2026 respectively. The application was made once, for the emulator as a whole; should RA treat the ports as separate emulators, their own six-month dates are December 9, 2026 and December 30, 2026.

---

## E. Defaults and UX

> *When users log in to their RetroAchievements accounts, enabling hardcore by default is recommended, but not required. If casual is the default, enabling hardcore must be one click/tap away and clearly indicated.*

✅ Met. Fresh installs default to hardcore mode (per RA's recommendation). The toggle itself is reachable in one click: Preferences → RetroAchievements → "Hardcore Mode" toggle button. The toggle is clearly labelled and explains exactly what it disables. Existing users who had previously saved casual keep their preference — only fresh installs are affected by the default.

**Code reference:** Toggle — [`PreferencesWindow.xaml`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Views/PreferencesWindow.xaml) (`RAHardcoreToggle`). Default value — [`ConfigurationModels.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Configuration/ConfigurationModels.cs) (`HardcoreMode = true`).

> *Hardcore state must be visibly indicated in the UI during play.*

✅ A red "HARDCORE" pill is shown in the emulator window's persistent status bar, alongside the recording indicator. The pill lives outside the fading overlay HUD, so it is on screen at all times while a hardcore session is active.

**Code reference:** Pill markup — [`EmulatorWindow.xaml`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Views/EmulatorWindow.xaml) (`HardcoreIndicator` border in the status bar). Visibility wiring — [`EmulatorWindow.xaml.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Views/EmulatorWindow.xaml.cs) (`ApplyHardcoreHudVisibility`, called immediately after `InitRetroAchievements`).

---

## F. Transparency and Legality

> *Monetization must include a features matrix (free vs paid) with exact limits (e.g., cloud-save quotas). Paid features must not undermine hardcore rules.*

✅ Emutastic is fully free, open-source software. There are no paid tiers, no in-app purchases, no premium features, no subscription quotas, no cloud-save tiers. The features matrix is trivially "everything, for everyone." Source at [github.com/codingncaffeine/Emutastic](https://github.com/codingncaffeine/Emutastic).

> *Publish a page (or otherwise have accessible) a listing of every shipped FOSS core, its license, and any relevant upstream links.*

✅ Met. See the [[Cores]] wiki page — every core Emutastic surfaces is listed with its upstream repository link and license summary. The page also documents Emutastic's distribution model (Emutastic itself ships no core binaries; the in-app Core Manager downloads directly from libretro's buildbot).

> *Non-commercial licenses may not be shipped if there is any commercialization without written permission from rightsholders.*

✅ Not applicable. Emutastic is non-commercial. Additionally, Emutastic does not redistribute any core binaries — users download cores directly from libretro's buildbot, so the non-commercial-licensed cores (Snes9x, Genesis Plus GX, FBNeo, ProSystem, SAME CDi, MAME 2003-Plus) are not redistributed by Emutastic.

> *GPL/LGPL/MPL/etc. obligations must be satisfied for any distributed binaries.*

✅ Met. Emutastic itself is GPL-3.0; full source at [github.com/codingncaffeine/Emutastic](https://github.com/codingncaffeine/Emutastic) with the [LICENSE.txt](https://github.com/codingncaffeine/Emutastic/blob/main/LICENSE.txt) file at the repository root. For core binaries, Emutastic is not the distributor — see the [[Cores]] page for the distribution-model documentation. License obligations on the GPL/LGPL/MPL-licensed cores attach to libretro's buildbot at the point of binary distribution.

> *Privacy policy with data retention periods, server locations/countries, GDPR compliance details.*

✅ Met. See the [[Privacy Policy|Privacy-Policy]] wiki page. Summary: Emutastic collects, stores, transmits, and sells no personal data; operates no servers; contains no telemetry, analytics, or crash reporting. The policy itemizes every outbound network connection, grouped by feature (RetroAchievements, artwork and metadata including the Steam store lookups for the Windows platform, downloadable assets, cloud sync, the update check), with what is sent and what is received in each case; the list is re-checked against the URLs in the source at every audit.

---

## G. Auto-fail Criteria

* **Loading save states in hardcore mode** — ✅ Blocked. See Section B and [`RequestLoad` in `EmulatorWindow.xaml.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Views/EmulatorWindow.xaml.cs).
* **Allowing rewind / slo-mo / frame advance in hardcore mode** — ✅ N/A. These features do not exist in the codebase.
* **Allowing gameplay-altering cheats in hardcore mode** — ✅ Blocked at the [`ApplyAllCheats`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Views/EmulatorWindow.xaml.cs) chokepoint; from v1.9.2 the cores' own cheat options are locked too ([`HardcoreLaunchPolicy`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Services/HardcoreLaunchPolicy.cs)). See Section B.
* **Ability to switch to hardcore mode without a reset** — ✅ The toggle lives in Preferences, but a running session keeps the decision taken at launch ([`DecideHardcoreForLaunch`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Views/EmulatorWindow.xaml.cs), read through `IsHardcoreActive()`); turning hardcore on applies to the next launch, which is a full game load.
* **Identifying the emulator to the server with a non-unique user agent** — ✅ Unique `Emutastic/<version>` prefix. See Section C and [`EmutasticUserAgent.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Services/EmutasticUserAgent.cs).
* **Undisclosed history of the emulator identifying itself to RetroAchievements using another emulator's user agent** — ✅ N/A. No such history.
* **Shipping non-commercial cores while any commercialization or in-app purchases exists without written permission** — ✅ N/A. Emutastic is fully free; no commercialization.
* **Privacy policy with placeholders/contradictions** — ✅ Met. See the [[Privacy Policy|Privacy-Policy]] wiki page (Section F).

---

## H. Banned Emulators

> *Afterplay: Shipped cheat tool to hardcore players, modified to bypass suspension.*

➖ Not applicable. Emutastic is not on the banned list, has no history of shipping cheat tools to hardcore players, and has not been modified to bypass any RA enforcement action.

---

## Residual items

None of the items below block any auto-fail criterion. They are noted for completeness.

### Hardcore default-on

Section E recommends — but does not require — hardcore by default. Emutastic ships with hardcore as the default for fresh installs (as of v1.7.0). Existing users who had previously chosen casual are not affected.

### RAIntegration toolkit

Section A recommends the RAIntegration DLL bridge for Windows builds. Not implemented; RA's stated consequence (a Downloads-page blurb and a ticket warning for players) is accepted for now.

### Disc swap verification needs an `.m3u`

The disc file rcheevos verifies on a swap comes from the launch playlist, so a multi-disc game imported as separate single-disc entries cannot swap in hardcore (the importer bundles disc sets into an `.m3u` automatically — see [[Disk Swapping|Disk-Swapping]]). Asking the core for the path through the disk-control EXT interface's `get_image_path` would remove that dependence; not done yet.

### PSP carve-out

With `ppsspp_cheats` locked in hardcore (Section B), the outright refusal of hardcore on PSP is belt-and-braces. It stays until the lock has been exercised across a few releases.

---

## Implementation reference index

Quick lookup for the hardcore-specific code. All links are to the live `main` branch — verification against the most current state.

| Concern | Location | Symbol |
|---|---|---|
| Hardcore state helper | [`EmulatorWindow.xaml.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Views/EmulatorWindow.xaml.cs) | `IsHardcoreActive()` |
| Hardcore session snapshot | [`EmulatorWindow.xaml.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Views/EmulatorWindow.xaml.cs) | `_raHardcoreActive`, set inside `InitRetroAchievements` |
| Launch decision (setting, PSP and ROM-patch carve-outs) | [`HardcoreLaunchPolicy.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Services/HardcoreLaunchPolicy.cs), [`EmulatorWindow.xaml.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Views/EmulatorWindow.xaml.cs) | `Evaluate`, `DemotionMessage`; `DecideHardcoreForLaunch`, `_raHardcoreIntent` |
| Cheat core-option lock | [`HardcoreLaunchPolicy.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Services/HardcoreLaunchPolicy.cs), [`EmulatorWindow.xaml.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Views/EmulatorWindow.xaml.cs) | `IsCheatCoreOption`, `LockedValue`; the `RETRO_ENVIRONMENT_GET_VARIABLE` case |
| Disc swap → rcheevos media check | [`EmulatorWindow.xaml.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Views/EmulatorWindow.xaml.cs), [`DiscPlaylist.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Services/DiscPlaylist.cs), [`RetroAchievementsClient.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Services/RetroAchievementsClient.cs) | `SwapToNextDisk`, `SwapDisc`, `RaChangeMedia`; `ResolveDiscPath`; `ChangeMedia` |
| Drop to casual when rcheevos rejects a disc | [`EmulatorWindow.xaml.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Views/EmulatorWindow.xaml.cs) | `DropHardcoreForSession` |
| Self-test of the pure rules (runs in CI on every push) | [`HardcoreSelfTest.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/HardcoreSelfTest.cs), [`build.yml`](https://github.com/codingncaffeine/Emutastic/blob/main/.github/workflows/build.yml) | `--selftest-hardcore`; "Hardcore self-test" step |
| Save state load gate (chokepoint) | [`EmulatorWindow.xaml.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Views/EmulatorWindow.xaml.cs) | `RequestLoad` |
| Save state load gate (startup path) | [`EmulatorWindow.xaml.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Views/EmulatorWindow.xaml.cs) | `_pendingLoadStatePath` block |
| Save state load gate (defense-in-depth on picker) | [`EmulatorWindow.xaml.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Views/EmulatorWindow.xaml.cs) | `LoadStateBtn_Click` |
| Cheat apply gate (chokepoint) | [`EmulatorWindow.xaml.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Views/EmulatorWindow.xaml.cs) | `ApplyAllCheats` |
| Per-frame AR-write no-op (defense) | [`EmulatorWindow.xaml.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Views/EmulatorWindow.xaml.cs) | `ApplyFrontendArToRam` early-return |
| HUD button visibility | [`EmulatorWindow.xaml.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Views/EmulatorWindow.xaml.cs) | `ApplyHardcoreHudVisibility` |
| HARDCORE status indicator (markup) | [`EmulatorWindow.xaml`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Views/EmulatorWindow.xaml) | `HardcoreIndicator` border |
| Hardcore toggle UI | [`PreferencesWindow.xaml`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Views/PreferencesWindow.xaml) | `RAHardcoreToggle` |
| User-Agent builder | [`EmutasticUserAgent.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Services/EmutasticUserAgent.cs) | `Build()` |
| User-Agent on rcheevos HTTP | [`RetroAchievementsClient.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Services/RetroAchievementsClient.cs) | `CreateRcheevosHttp` |
| User-Agent on Web API HTTP | [`RetroAchievementsService.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Services/RetroAchievementsService.cs) | `BuildHttp` |
| Cheat-support classification | [`CheatSupport.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Services/CheatSupport.cs) | `Lookup`, `CheatSupportLevel` |
