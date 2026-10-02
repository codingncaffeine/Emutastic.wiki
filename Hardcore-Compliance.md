# Hardcore Compliance

This page tracks how Emutastic implements every item in [RetroAchievements' hardcore-mode compliance requirements](https://docs.retroachievements.org/general/hardcore-compliance-requirements.html). Sections below mirror RA's own structure (A–H) and address each bullet on the official list.

**Status**: Re-audited September 23, 2026 against the current text of RA's page (last substantive change April 9, 2026; on June 30, 2026 RA renamed "Softcore" to "Casual", and this page and the app follow that wording). Code and documentation are current as of v1.8.10, which added the two items the re-audit found: the achievement runtime now resets with the game, and disc swaps are checked by rcheevos. The eligibility timeline (Section D) gates formal application until October 14, 2026 (six-month rule). Optional items are tracked at the bottom; nothing on the auto-fail list is outstanding.

---

## A. RetroAchievements Features

> *User must be able to conveniently access the list of achievements within the emulator.*

✅ The achievements list for the active game appears on the game detail card, accessible from the library by clicking any title. A dedicated Achievements tab in the main window shows account-wide stats, recent unlocks, the trophy case, library spotlight, community pulse, top-10 leaderboard, and a year-view heatmap.

**Code reference:** Game-detail RA section — [`GameDetailWindow.xaml`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Views/GameDetailWindow.xaml) (`RASection`) and [`GameDetailWindows.xaml.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Views/GameDetailWindows.xaml.cs). Achievements tab — [`MainWindow.xaml`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/MainWindow.xaml) (`TabAchievements`).

> *Triggers must evaluate correctly. Measured and Trigger flags must work properly.*

✅ Trigger evaluation is fully delegated to the rcheevos `rc_client` C library, which is the upstream reference implementation (12.5.0 as of v1.8.10). Frontend exposes the standard libretro `RETRO_MEMORY_*` regions, with pointers cached before `rc_client_begin_identify_and_load_game` so address validation succeeds during load. A game reset resets the runtime too (`rc_client_reset` runs alongside `retro_reset`, from the overlay's Reset button and when rcheevos itself requests one), so hit counts and active leaderboard attempts never carry across a reset.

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

* **Built-in cheat engine**: Emutastic's cheats system funnels every apply path through `ApplyAllCheats`, which short-circuits when hardcore is active. `_frontendArCheats` is forced empty, making the per-frame Action Replay write path a no-op. The in-game Cheats menu button is hidden from the HUD.
* **Mountable cheat devices**: No GameShark / Game Genie / Pro Action Replay device emulation is shipped. Cheat *codes* are applied via the libretro `retro_cheat_set` interface, which the same gate blocks.
* **External cheat files**: Cheats are stored as per-game JSON; the gate above prevents them from being read into core RAM in hardcore. The one cheats path Emutastic cannot reach from the frontend is PPSSPP's `cheats/<DiscID>.ini`, which the PPSSPP core reads directly without going through `retro_cheat_set` and which has no libretro environment callback for the frontend to signal hardcore state. To stay compliant, Emutastic **refuses hardcore mode on the PlayStation Portable system entirely** — launching a PSP game while hardcore is enabled drops to casual for that session with a transient message explaining why. Achievements still track, just on the casual leaderboard. The restriction lifts when upstream PPSSPP gains a hardcore-aware behavior in libretro mode.

**Code reference:** PSP carve-out — [`EmulatorWindow.xaml.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Views/EmulatorWindow.xaml.cs) (`InitRetroAchievements`, the `effectiveHardcore` snapshot path that demotes PSP launches to casual).

**Code reference:** Chokepoint gate — [`EmulatorWindow.xaml.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Views/EmulatorWindow.xaml.cs) (`ApplyAllCheats`). All callers route through it: launch-time apply, post-state-load re-apply, `ExecuteCheatsApplyOnEmuThread`, in-game editor save. Per-frame AR write — same file (`ApplyFrontendArToRam`, early-returns when `_frontendArCheats` is empty). Cheat-support classification — [`CheatSupport.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Services/CheatSupport.cs).

> *Rewind is disabled in hardcore.*

✅ Emutastic does not implement rewind. A `RewindEnabled` config field exists as a placeholder but is not wired to any runtime code — there is no rewind buffer, no rewind hotkey, no rewind UI.

**Code reference:** Dead field — [`ConfigurationModels.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Configuration/ConfigurationModels.cs) (`RewindEnabled`). Search the repo for `RewindEnabled` to confirm no consumers exist.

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

✅ The hardcore setting is read exactly once per launch: it is snapshotted into `_raHardcoreActive` inside `InitRetroAchievements`, before the game runs its first frame, and never re-read during the session. Preferences *is* reachable while a game is running (the in-game overlay's Edit Controls button opens it, and the library window stays open behind the game), so the toggle can be flipped mid-session — but the running session keeps the mode it launched with. Turning hardcore on therefore never takes effect on a running game; it applies to the next launch, which is by construction a fresh session with a full game load. Turning it off mid-session likewise waits for the next launch, which is stricter than RA requires.

**Code reference:** Snapshot and helper — [`EmulatorWindow.xaml.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Views/EmulatorWindow.xaml.cs) (`_raHardcoreActive` field, `IsHardcoreActive()`, snapshot assignment inside `InitRetroAchievements`). Toggle UI — [`PreferencesWindow.xaml`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Views/PreferencesWindow.xaml) (`RAHardcoreToggle`).

> *Users should be allowed to create save states while in hardcore for debugging purposes, but those states cannot be loadable when hardcore mode is enabled.*

✅ Explicit design — save paths (F5, Save State button, in-game save menu) are untouched. Load paths (above) are blocked.

**Code reference:** Save chokepoint — [`EmulatorWindow.xaml.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Views/EmulatorWindow.xaml.cs) (`RequestSave`) — confirm absence of hardcore guard.

> *Memory editors, debuggers, and/or scripting/TAS/recorded input playback are strictly prohibited.*

✅ Emutastic ships none of these. There is no memory editor, hex viewer, RAM watch, debugger, scripting host, frame-by-frame TAS recorder, input-replay system, or save-and-replay UI.

**Code reference:** Verification by negative — search the [main repo](https://github.com/codingncaffeine/Emutastic) for `RamWatch`, `MemoryEditor`, `Debugger`, `TAS`, `InputReplay`, or `MovieRecord`. No matches.

**Disc swaps** (not a listed bullet, but the same integrity concern): rcheevos verifies every inserted disc against the loaded game through `rc_client_begin_identify_and_change_media`, and drops a hardcore session to casual itself when the disc is not recognised. The Windows build has no user-facing disc-swap control yet; its internal `SwapDisc` helper refuses to run in a hardcore session because it cannot supply the disc file for that check. The Linux and macOS builds, which do expose a swap chord, resolve the next disc from the launch playlist and route it through that call.

---

## C. Identity and Integrity of the Client

> *Format: `EmulatorName/v1.0.0 (OSName 10.0) core_name/v0.5.0`*

Emutastic sends, on the rcheevos HTTP client (every login, identify, unlock and leaderboard request):

```
Emutastic/1.8.10 (Windows 11) mesen_libretro/0.9.9
```

and on the public Web API client, which is not tied to a running core:

```
Emutastic/1.8.10 (Windows 11)
```

All three segments of RA's format are present on gameplay traffic. The core segment is stamped from the loaded core's `retro_get_system_info()` name and version before the client's first request (`SetCoreContext`), and both tokens are sanitised so the header stays a valid product token (spaces and slashes become dashes).

**Code reference:** UA builder — [`EmutasticUserAgent.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Services/EmutasticUserAgent.cs) (`Build`). rcheevos HTTP client wiring — [`RetroAchievementsClient.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Services/RetroAchievementsClient.cs) (`CreateRcheevosHttp`). Web API HTTP client wiring — [`RetroAchievementsService.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Services/RetroAchievementsService.cs) (`BuildHttp`).

> *Segment A (Required): The emulator name and version. Versions must be numeric and incrementing, with the exception of an optional 'v' prefix.*

✅ Emutastic uses semantic versioning (1.8.10 as of this release), numeric and incrementing across every release tag. The Windows, Linux and macOS builds are one emulator to RA: all three identify as `Emutastic/` and, since September 23, 2026, share one version line (the Linux and macOS ports moved from their own 0.x numbering to 1.8.10 so the "numeric and incrementing" rule holds for the name as a whole). The OS segment tells the platforms apart.

> *Segment B (Optional): The operating system name and version.*

✅ Reported as `Windows 10` or `Windows 11` based on the OS build number (build ≥ 22000 reports as Windows 11). The Linux and macOS builds report their distribution or OS name in the same position.

> *Segment C (Optional but strongly advised): The core name and version. Versions should ideally be numeric or follow semver conventions.*

✅ Per-core version is appended when the active core exposes it through `retro_get_system_info().library_version`. Cores without a version string are reported by name only.

> *Emulators discovered to have previously identified as another client (intentionally or not) must disclose this when applying for compliance.*

➖ Not applicable. Emutastic has never identified as another client. The User-Agent prefix has been `Emutastic/` from the first commit that wired up an HTTP path to RA.

---

## D. Eligibility Timeline

> *The emulator, or the parent emulator it is forked from, must have been publicly available for at least 6 months before it will be considered for hardcore compliance approval.*

⏳ Pending. Emutastic is an original codebase, not a fork. First public release: April 14, 2026. Earliest application date: October 14, 2026.

The Linux and macOS builds are ports of this codebase under the same name and User-Agent, first published June 9, 2026 and June 30, 2026 respectively. The application will be made once, for the emulator as a whole, on the Windows date; should RA treat the ports as separate emulators, their own six-month dates are December 9, 2026 and December 30, 2026.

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

✅ Met. See the [[Privacy Policy|Privacy-Policy]] wiki page. Summary: Emutastic collects, stores, transmits, and sells no personal data; operates no servers; contains no telemetry, analytics, or crash reporting. The policy itemizes every outbound network connection (RetroAchievements, ScreenScraper, ArcadeDatabase, libretro buildbot, libretro thumbnails, GitHub Releases) with what is sent and what is received in each case.

---

## G. Auto-fail Criteria

* **Loading save states in hardcore mode** — ✅ Blocked. See Section B and [`RequestLoad` in `EmulatorWindow.xaml.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Views/EmulatorWindow.xaml.cs).
* **Allowing rewind / slo-mo / frame advance in hardcore mode** — ✅ N/A. These features do not exist in the codebase.
* **Allowing gameplay-altering cheats in hardcore mode** — ✅ Blocked at the [`ApplyAllCheats`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Views/EmulatorWindow.xaml.cs) chokepoint. See Section B.
* **Ability to switch to hardcore mode without a reset** — ✅ Toggle not accessible during play; flag snapshotted at session start via [`IsHardcoreActive()`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Views/EmulatorWindow.xaml.cs).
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

### Disc swap in the Windows build

Section B's integrity rule for inserted media is enforced by refusing swaps in hardcore until the swap path can hand rcheevos the disc file. A user-facing swap control, when it arrives, must call `rc_client_begin_identify_and_change_media` with that file, as the Linux and macOS builds already do.

---

## Implementation reference index

Quick lookup for the hardcore-specific code. All links are to the live `main` branch — verification against the most current state.

| Concern | Location | Symbol |
|---|---|---|
| Hardcore state helper | [`EmulatorWindow.xaml.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Views/EmulatorWindow.xaml.cs) | `IsHardcoreActive()` |
| Hardcore session snapshot | [`EmulatorWindow.xaml.cs`](https://github.com/codingncaffeine/Emutastic/blob/main/Emutastic/Views/EmulatorWindow.xaml.cs) | `_raHardcoreActive`, set inside `InitRetroAchievements` |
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
