# MacShell — Deploy & Stay in Sync on a ThinkPad T14 Gen 1 (Intel)

This guide covers how to get the CPU/battery-efficiency changes from
`docs/CPU-BATTERY-EFFICIENCY.md` running on your ThinkPad T14 Gen 1 Intel
10th-gen laptop, forked on GitHub, and how to keep your local configuration
working when the upstream creator (0-ss/MacShell) releases updates.

**Assumptions:** you run Hyprland 0.55+ with a Lua config (`hyprland.lua`) and
Quickshell 0.3.x, exactly as MacShell targets.

---

## 1. What was changed (the efficiency patch)

Four QML files were edited. Nothing in the Liquid Glass shader, the default
look, or the crash-safety code (CaptureGate / preClose / SafeCapture) was
touched.

| File | Change | Effect |
|------|--------|--------|
| `MacShell/shell.qml` | hyprctl geometry poller idle `250 → 1000 ms`, hot `90 → 60 ms` | ~4× fewer idle `hyprctl` process spawns |
| `MacShell/shell.qml` | `ipcPoll` fast path capped at `~30 Hz` hot, `1 Hz` idle | fewer Qt main-thread wakeups |
| `MacShell/shell.qml` | wallpaper refresh `4000 → 30000 ms` | wallpaper process spawn every 30 s instead of every 4 s |
| `MacShell/MacWidgets.qml` | `saveTimer` 400→1000 ms, `rescaleTimer` 300→1000 ms | fewer settings/rescale wakeups |
| `MacShell/MacWidgets.qml` | lyrics/player poll `250/1000 → 500/2000 ms` | slower media polling |
| `MacShell/LiveWall.qml` | `active: lw.active && !lw.paused` | video decoder torn down when paused |
| `MacShell/MacDock.qml` | dock live previews off by default (`showThumbs: false`) | stops constant window captures |
| `MacShell/MacDock.qml` | Dock blur boost `8 → 4` | less backdrop-blur GPU cost |

Liquid Glass remains the default appearance. These are idle-focused changes;
interaction responsiveness is preserved (hot path still runs while windows
move).

---

## 2. Prerequisites on the ThinkPad

Before installing, confirm these are present:

- Hyprland 0.55+ (Lua config path preferred: `~/.config/hypr/hyprland.lua`)
- Quickshell 0.3.x (`qs` on PATH)
- `qt6-shadertools` (provides `qsb` for the Liquid Glass `.frag` compilation)
- `curl`, `awk` (used by the wallpaper lookup inside `shell.qml`)
- Optional but recommended: `tlp`, `thermald`, `intel_gpu_top`, `powertop`

Verify:
```bash
qs --version
hyprctl --version
which qsb
```

---

## 3. Step 1 — Fork MacShell on GitHub

1. Open https://github.com/0-ss/MacShell
2. Click **Fork** → **Create fork** (fork to your own GitHub account).
3. You now own `https://github.com/<your-username>/MacShell`.

---

## 4. Step 2 — Clone your fork to the laptop

On the ThinkPad:

```bash
git clone https://github.com/<your-username>/MacShell.git ~/MacShell
cd ~/MacShell
```

Add the original repo as an `upstream` remote so you can pull creator updates:

```bash
git remote add upstream https://github.com/0-ss/MacShell.git
git fetch upstream
```

Create a personal branch for your T14 efficiency changes so they stay separate
from upstream `main`:

```bash
git checkout -b t14-efficiency
```

---

## 5. Step 3 — Apply the efficiency changes

Apply the edits from `docs/CPU-BATTERY-EFFICIENCY.md` to the four QML files.
You can either:

- **Manually edit** the four files using the exact replacements in that doc, or
- **Apply a patch** if you save the `git diff` as a file and run `git apply`.

The changed files are:

```
MacShell/shell.qml
MacShell/MacWidgets.qml
MacShell/LiveWall.qml
MacShell/MacDock.qml
```

Commit them on your branch:

```bash
git add MacShell/shell.qml MacShell/MacWidgets.qml \
      MacShell/LiveWall.qml MacShell/MacDock.qml
git commit -m "efficiency: throttle polling/timers for T14 Gen 1 Intel

- slower idle geometry poller and capped ipcPoll fast path
- wallpaper refresh every 30 s instead of 4 s
- slower settings/rescale/lyrics timers
- tear down LiveWall video decoder when paused
- dock live previews off by default; lower Dock blur boost

Liquid Glass is kept as the default appearance."
```

---

## 6. Step 4 — Install and run on Hyprland

### Option A: installer (recommended first time)

```bash
cd ~/MacShell
bash install.sh
```

The installer:
- copies the shell to `~/.config/quickshell/MacShell`
- installs `~/.local/share/macshell/bin/macshell-start` and `~/.local/bin/macshell-start`
- writes `~/.config/hypr/macshell.lua` (autostart + keybinds)
- loads it from your `hyprland.lua`, or adds an `exec-once` line to `hyprland.conf`

Then make sure your Hyprland config sources it:

```lua
-- in ~/.config/hypr/hyprland.lua
source = ~/.config/hypr/macshell.lua
```

or, if you use `hyprland.conf`, add:

```
exec-once = ~/.local/bin/macshell-start
```

### Option B: manual copy (no installer)

```bash
cp -r ~/MacShell/MacShell ~/.config/quickshell/MacShell
qs -c MacShell          # test it manually first
```

If it looks good, add `qs -c MacShell` (wrapped in `macshell-start`) to your
Hyprland autostart.

### Power-saving runtime hints (T14)

These are optional and do not change the code:

- `MACSHELL_CHURNPAUSE=1` restores the older pause-while-windows-open/close
  behavior (less capture churn, slightly more glass freeze). Not needed for
  the efficiency patch; leave unset unless you hit capture storms.
- Run the shell on battery with `powerprofilesctl set power-saver` and confirm
  `tlp` is active.
- Keep `hypridle` only for the sleep lock (`enable-sleep-lock.sh`); don't run a
  second bar/dock/notification daemon alongside MacShell.

---

## 7. Step 5 — Verify efficiency on the T14 Gen 1

Establish a baseline on `main` (no patch), then re-check on `t14-efficiency`.

```bash
# quickshell CPU at idle (want < 5 %)
top -p $(pgrep quickshell)

# iGPU busy (want ~0 % when nothing moves)
intel_gpu_top

# battery drain in watts
upower -i /org/freedesktop/UPower/devices/battery_BAT0 | grep -E "energy-rate|power supply"

# idle wakeups per second
sudo powertop --auto-tune   # then watch the Wakeups column in powertop

# watch for capture/frame storms while opening/closing windows
WAYLAND_DEBUG=1 qs -c MacShell
```

Success criteria on idle desktop:
- `quickshell` < 5 % CPU
- iGPU near 0 % busy
- measurable watt drop on battery (roughly 8–10 W → 5–6 W class, depends on panel/brightness)

---

## 8. Step 6 — Keep your config across upstream updates

This is the part that trips people up: if you commit your changes directly on
`main` and then `git pull`, the creator's changes can conflict with or overwrite
your efficiency edits. Follow this workflow instead.

### Golden rule

- **Never work directly on `main`.** Keep `main` as a clean mirror of upstream.
- Do all local changes on `t14-efficiency` (or another personal branch).
- Machine-specific or secret files (your edited `hyprland.lua`, wallpaper
  paths, tokens) should **not** be committed to the public fork. Keep them in a
  separate local branch or out of the repo entirely.

### Adding upstream

```bash
cd ~/MacShell
git remote add upstream https://github.com/0-ss/MacShell.git
git fetch upstream
```

### When the creator releases an update

```bash
# 1. Make sure your local main matches upstream
git checkout main
git fetch upstream
git reset --hard upstream/main   # discards any local main commits (none expected)

# 2. Re-apply your efficiency work on top of the new upstream
git checkout t14-efficiency
git rebase upstream/main

#   If the creator changed the same QML lines you edited, git will pause with
#   a conflict. Open the file, choose the resolution you want, then:
#     git add <resolved-file>
#     git rebase --continue

# 3. Re-test on the T14 (Step 7), then push your branch
git push -u origin t14-efficiency
```

### Alternative: merge instead of rebase

If you prefer not to rewrite history:

```bash
git checkout t14-efficiency
git merge upstream/main
# resolve conflicts if any, then test and push
```

Rebase keeps a cleaner linear history; merge preserves exact branch topology.
Either works—pick one and stay consistent.

### Handling conflicts in the four patched QML files

Because the creator may edit `shell.qml`, `MacWidgets.qml`, `LiveWall.qml`, or
`MacDock.qml`, conflicts are expected over time. Resolve them by:

1. Keeping upstream's new behavior unless it directly undoes an efficiency win.
2. Re-applying your interval/poller changes around upstream's new code.
3. Re-testing with `top` / `intel_gpu_top` / `upower` after the resolve.

### Keeping local Hyprland config out of the public fork

The installer writes `~/.config/hypr/macshell.lua` and may touch your
`hyprland.lua` / `hyprland.conf`. These contain your username, paths, and
keybind preferences. Do not commit them to your public fork. Options:

- Keep a separate local-only branch `t14-config` that holds your Hyprland
  snippets, never pushed to GitHub.
- Or store them outside the repo (e.g. `~/.config/hypr/local/`) and symlink.

---

## 9. Rollback if something breaks

If the patched shell feels sluggish or a capture issue appears:

```bash
# temporarily switch back to unpatched upstream main
git checkout main
bash install.sh        # or re-copy ~/.config/quickshell/MacShell
# restart Hyprland or run: qs -c MacShell
```

Your `t14-efficiency` branch is untouched, so you can re-apply later after
debugging.

---

## 10. Summary checklist

- [ ] Fork `0-ss/MacShell` on GitHub
- [ ] Clone your fork to `~/MacShell` on the ThinkPad
- [ ] `git remote add upstream ...` and `git fetch upstream`
- [ ] Create branch `t14-efficiency`; apply the 4 QML edits; commit
- [ ] Run `bash install.sh` (or manual copy) and source `macshell.lua` in Hyprland
- [ ] Verify with `top`, `intel_gpu_top`, `upower`, `powertop`
- [ ] On future updates: `git checkout main`, `git reset --hard upstream/main`,
      `git checkout t14-efficiency`, `git rebase upstream/main`, resolve conflicts,
      re-test, push.

Liquid Glass stays the default throughout; only the idle polling, timer, decoder,
and preview behavior are tuned for the T14 Gen 1's thermals and battery.
