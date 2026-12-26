# MacShell — CPU & Battery Efficiency Plan

**Target machine:** ThinkPad T14 Gen 1 (Intel, Comet Lake CPU + Intel UHD 620 iGPU)
**Symptom:** ~50 % of one CPU core constantly, even on minimal use; laptop overheats fast and burns battery despite TLP.
**Status:** documentation only — no code changes yet. This is the reference we implement against.

---

## 1. What "50 % of one core constantly" means on this hardware

A Comet Lake core at ~50 % while the desktop is idle is almost never "useful work". It is a **busy loop / polling spin** somewhere in the shell or its helpers that keeps the CPU out of its deep C-states and keeps the Intel UHD 620 (which shares memory bandwidth with the CPU) from idling into RC6. On a T14 Gen 1 that shows up as:

- one `quickshell` core pinned at ~40–60 %,
- the package staying warm,
- the fan spinning or the chassis getting hot,
- battery life cut roughly in half even with `tlp`.

So the first optimization goal is **idle**: make the shell do essentially nothing when no window is moving, no popover is open, and no media is playing.

---

## 2. Root-cause hotspots (with file:line references)

These are the CPU/battery drains I found reading the repo, ordered roughly by expected idle impact.

### 2.1 Hyprctl geometry poller — `MacShell/shell.qml:150–244`

`geoProc` spawns this pipeline on a timer:

```
printf '{"m":'; hyprctl -j monitors; printf ',"c":'; hyprctl -j clients; printf '}'
```

- **Hot rate:** every **90 ms** while anything moves (`shell.qml:241`).
- **Idle rate:** every **250 ms** once quiet for 1.5 s (`shell.qml:241`, `shell.qml:166`).
- Each poll spawns **3 processes** (`sh`, `hyprctl`, `hyprctl`) and parses JSON on the Qt main thread.
- Even at idle that is ~4 process spawns/second just to ask "did anything move?" — constant wakeups, CPU, and memory pressure.

The poller only needs to run while `barWantsGeo` or `dockWantsGeo` is true, and only while the Liquid Glass backdrops actually need live geometry.

### 2.2 Fast IPC geometry path — `MacShell/shell.qml:308–311`

When Quickshell's `Hyprland` IPC works, `ipcPoll()` runs at:

- **60 Hz (every 16 ms)** while `geoHot`,
- **2.5 Hz (every 400 ms)** otherwise.

`geoHot` gets set on *any* window event and stays hot for 1.5 s (`shell.qml:166`). While a window is being dragged/resized this 60 Hz path keeps the Qt main thread busy — fine during interaction, wasteful the rest of the time.

### 2.3 Wallpaper refresh — `MacShell/shell.qml:317–359`

`wpProc` runs a shell pipeline (`sh` + `awk` + `swww`/`awww`/`hyprpaper`/grep) on a timer:

- **every 4000 ms** (`shell.qml:359`, down from 15 s),
- restarted on every workspace/monitor event via `wpKick` (`shell.qml:145`).

That is a process spawn **every 4 seconds** just to learn where the wallpaper image is, even when no glass backdrop is visible.

### 2.4 Liquid Glass fragment shaders — `MacShell/liquidglass.frag`

`liquidglass.frag` runs per-fragment on the GPU:

- a **24-tap blur** (`TAPS = 24`, `liquidglass.frag`),
- **dispersion** sampling the backdrop per colour channel (3× samples),
- mipmap LOD selection,
- Snell's-law refraction through a squircle bezel.

The Dock spans the full screen width, and the same glass is used by menus, popovers, Control Center, the Settings window, and widget backdrops (`WidgetVisual.qml`). On Intel UHD 620 this is a continuous GPU + memory-bandwidth draw that prevents the iGPU from entering RC6, which is exactly the "hot laptop, short battery" profile.

There is a cheaper fallback: `dockStyle: "blur"` uses Hyprland's own compositor blur (no MacShell shader) — see `MacDock.qml:181`.

### 2.5 LiveWall animated wallpaper — `MacShell/LiveWall.qml`

When "Animated wallpaper in glass" is on, a 720p/30 fps video is decoded continuously and composited into the glass backdrops (`MediaPlayer` + `VideoOutput`, looped forever). The decoder is only *paused* (`paused`), not torn down, when the desktop is covered — so it still holds resources.

### 2.6 Window captures / ScreencopyViews — `MacShell/MacDock.qml`, `MacShell/CaptureGate.js`

- Dock live preview thumbnails capture each open window continuously (`showThumbs: true`, `MacDock.qml:208`; `windowCapture: true`, `MacDock.qml:209`).
- Liquid Glass backdrops capture live windows behind menus/popovers (`ShaderEffectSource live: true`, e.g. `MacDock.qml:1023,1321`).
- Every capture is a Wayland frame request to Hyprland; many simultaneous captures plus a screen recorder is what previously killed the Wayland connection ("invalid object NN"). CaptureGate staggers context creation (`SLOT_MS = 35 ms`) and detects "storms" (`CaptureGate.js`), but captures still run constantly.

### 2.7 Weather data polling — `MacShell/MacWidgets.qml:534–612`

- Weather refreshed every **15 min** (`15 * 60 * 1000`, `MacWidgets.qml:536`) via `curl` to `geocoding-api.open-meteo.com` and `api.open-meteo.com`.
- Geolocation first hits `ipwho.is`, falling back to `ipapi.co` (`MacWidgets.qml:578–579`) — two network round-trips per refresh.
- Failure path retries with exponential backoff (`5 s → 2 min`, `MacWidgets.qml:549`).

15 min is not the idle problem, but it wakes the CPU and radio on battery and is wasteful when no weather widget is visible.

### 2.8 Lyrics fetching — `MacShell/MacWidgets.qml:407–468`

Lyrics are fetched from `lrclib.net` (and `genius-lyrics.py` scrapes Genius HTML) on a `500 ms` debounce (`MacWidgets.qml:405`) and polled at **250 ms while the lyrics panel is open** (`MacWidgets.qml:370`). Fine while open, but worth confirming nothing fetches while closed.

### 2.9 MPRIS player polling — `MacShell/MacWidgets.qml:369–370`

Player position/playback-status polled at **250 ms** (lyrics open) / **1 s** (closed). A 1 Hz poll is small, but it is one more timer the Qt event loop services every second.

### 2.10 Housekeeping timers — `MacShell/shell.qml`, `MacShell/MacWidgets.qml`

| Timer | Interval | File:line |
|---|---|---|
| `saveTimer` (settings) | 400 ms | `MacWidgets.qml:356` |
| `rescaleTimer` | 300 ms | `MacWidgets.qml:307` |
| `tlDebounce` (toplevel bookkeeping) | 120 ms | `shell.qml:206` |
| `churnRelease` | 350 ms | `shell.qml:111` |
| `storm` fail counter | 250 ms | `shell.qml:92` |
| `quietRelease` (capture gating) | 1500 ms | `shell.qml:63` |

Individually small, but together they keep the Qt main thread from ever going fully idle.

### 2.11 Autostarted daemons — `MacShell/macshell.lua`, `install.sh`

- `awww-daemon` is started on Hyprland start (`macshell.lua:6`) and kept running for wallpaper.
- `hypridle` / `hyprlock` and `hyprpaper`/`swww` may also run (`install.sh` lines ~354, 364).
- Duplicate bars/docks or notification daemons left running alongside MacShell double the cost.

---

## 3. Solution catalog (prioritized)

Each item below is a concrete change, its expected impact, the trade-off, and where to implement it. Impact ratings assume the T14 Gen 1 idle desktop (no popovers, no media, no recording).

### Phase 1 — Stop the constant CPU bleed (highest impact, lowest risk)

**S1. Make geometry polling event-driven, raise the idle floor — `shell.qml`**

- Keep `geoProc` (hyprctl) as the *fallback* only; prefer the zero-process `Hyprland` IPC fast path.
- Only run the fallback poller when `barWantsGeo || dockWantsGeo` AND the IPC path is broken.
- Raise the idle fallback interval from **250 ms → 1000–2000 ms** when nothing has changed for a while, and stop it entirely when no glass backdrop needs geometry.
- Lower the hot ceiling: cap `ipcPoll` at ~30 Hz (33 ms) instead of 60 Hz while dragging; it is imperceptible for a backdrop but halves main-thread wakeups.
- Suspend both paths while `macBar.gaming`, while the desktop is fully covered, or while on battery.

**S2. Throttle wallpaper refresh — `shell.qml:359`**

- Change the wallpaper poll from **4000 ms → 30–60 s** when idle.
- Rely on the existing event-driven `wpKick` (workspace/monitor events) for immediate updates; the timer is only a fallback.
- Stop the timer when `!(barWantsWallpaper || dockWantsWallpaper || widgetsWantWallpaper)`.

**S3. Default the Dock/bar to Hyprland compositor blur, not the Liquid shader — `MacDock.qml:181`, `MacBar.qml`**

- Ship `dockStyle: "blur"` (or `barStyle: "blur"`) as the default, with "liquid" an opt-in appearance setting.
- Compositor blur is implemented in Hyprland's renderer and is far cheaper on Intel iGPU than a per-fragment 24-tap refraction shader in a Quickshell item.
- Keep the Liquid Glass look available for users who want it (plugged-in, desktop use), but do not make it the idle default on a battery laptop.

**S4. Make Liquid Glass cheaper when it is used — `liquidglass.frag`, `MacDock.qml`, `MacBar.qml`**

- Reduce `TAPS` (24 → 12–16) and drop per-channel dispersion when `blurPx` is small.
- Lower default `glassBlur` for the Dock (`dockBlurBoost: 8`, `MacDock.qml:191`) and bar.
- Cache the backdrop texture: if `geoLast` fingerprint did not change, reuse the last captured frame instead of re-capturing/re-shading every frame.
- Add a "reduce glass on battery" mode that forces `blur` style and disables `grain`/`magnify`/rim passes.

**S5. Unload (don't just pause) LiveWall — `MacShell/LiveWall.qml`**

- When `active` becomes false (still wallpaper, gaming, desktop covered, battery), set `Loader.active = false` so the `MediaPlayer` decoder is destroyed, not merely paused.
- Only create the decoder when an animated wallpaper is actually selected and visible.

**S6. Dock previews off-by-default / on-hover — `MacDock.qml:208–209`**

- Default `showThumbs: false` or capture thumbnails only on hover, and at a low frame rate.
- Disable previews entirely while recording or on battery.
- Previews show the app icon instead of a live capture when off — no compositor frames.

### Phase 2 — Network & data (medium impact)

**S7. Weather: refresh less, only when visible — `MacWidgets.qml:536, 578–612`**

- 15 min → 30–60 min, and skip entirely when no weather widget is on the desktop.
- Do a single geolocation lookup and cache it; do not call both `ipwho.is` and `ipapi.co` on every refresh.
- Use the system geoclue/IP source if available instead of two HTTP round-trips.

**S8. Lyrics: fetch only when the panel is open — `MacWidgets.qml:370, 405–468`**

- Confirm the lyrics timer (250 ms) stops when the lyrics panel closes.
- Cache fetched lyrics keyed by artist+track; do not re-fetch on every track change if cached.

### Phase 3 — Timer & process hygiene (low-medium impact)

**S9. Slow down housekeeping timers — `shell.qml`, `MacWidgets.qml`**

- `saveTimer` 400 ms → 1000 ms (settings rarely need debounced saves that fast).
- `rescaleTimer` 300 ms → 1000 ms.
- `tlDebounce` 120 ms → 250 ms.
- These are small individually but remove several main-thread wakeups per second.

**S10. Prune bookkeeping tables — `shell.qml:tlPrune`**

- `tlPrune` already removes dead toplevels from `tlState.ready`. Keep it running and make sure `closingWins` does not grow unbounded (it is forgotten after 3000 ms, `shell.qml:129`).

### Phase 4 — Session-level (helps, but outside the shell proper)

**S11. Don't autostart duplicate daemons — `macshell.lua`, `install.sh`**

- Only start `awww-daemon` if no wallpaper daemon is already running.
- Ensure no second bar/dock/notification daemon runs alongside MacShell (they compete for the same Hyprland frames).
- Use `hypridle` only for the sleep lock, not for a second wallpaper or compositor.

---

## 4. ThinkPad T14 Gen 1 (Intel) specifics

| Factor | Recommendation |
|---|---|
| **CPU** | Comet Lake 4C/8T; one core at 50 % = polling spin. Target idle `quickshell` CPU < 5 %. |
| **GPU** | UHD 620 shares memory bandwidth with the CPU; avoid full-screen refraction shaders on battery. Prefer Hyprland compositor blur. |
| **Power** | Keep `tlp`, enable `thermald`, `intel_pstate` passive/active governor, runtime PM for USB/PCI, GPU RC6 enabled. |
| **Thermals** | T14 Gen 1 Intel is a thin chassis; reducing sustained GPU/CPU draw matters more than peak performance. |

---

## 5. How to measure and verify

Establish a baseline *before* any change, then compare after each phase.

**CPU / power**
```
top -p $(pgrep quickshell)           # quickshell %CPU (want <5 % idle)
powertop --auto-tune                 # idle wakeups/s, watts
upower -i /org/freedesktop/UPower/devices/battery_BAT0  # current W drain
powerprofilesctl status              # verify power-saver/balanced
```

**GPU**
```
intel_gpu_top                        # i915 render/busy % (want ~0 % idle)
```

**Wayland frame storms**
```
WAYLAND_DEBUG=1 qs -c MacShell       # watch for capture create/fail bursts
```

**Shell logs**
```
qs -c MacShell  # run in a terminal to see console.log / QML warnings live
```

**Per-event sampling**
```
perf top -e cpu-clock  # confirm timers/pollers, not shader loops, dominate idle
```

Success criteria for idle on the T14 Gen 1:
- `quickshell` < 5 % CPU on a still desktop,
- iGPU near 0 % busy when no glass/animation is visible,
- fewer hyprctl/wallpaper process spawns per minute,
- measurable watt drop on battery (e.g. from ~8–10 W idle toward ~5–6 W).

---

## 6. Suggested phased action plan

| Week | Focus | Items |
|---|---|---|
| 1 | Measure + polling | Baseline; **S1**, **S2** |
| 2 | GPU/glass | **S3**, **S4**, **S5** |
| 3 | Previews + data | **S6**, **S7**, **S8** |
| 4 | Timers + validate | **S9**, **S10**, re-measure against success criteria |

Implement one item at a time, re-measure idle CPU/watts on the T14 Gen 1 after each, and revert anything that changes the look without a clear power win.

---

## 7. Non-goals

- Do **not** remove Liquid Glass — keep it as an opt-in appearance choice for plugged-in/desktop use.
- Do **not** change Hyprland behavior outside MacShell's own config (`macshell.lua`, `hypr-macshell/`, shell.qml).
- Do **not** break crash-safety fixes already in place (CaptureGate gating, `preClose`, SafeCapture) — efficiency changes must keep those.
