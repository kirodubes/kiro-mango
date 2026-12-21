# Changelog

All notable changes to **kiro-mango** are documented here.
Format: one dated entry per day (`YYYY.MM.DD`), newest first.

## 2026.12.21

### What Changed
- **Super+Ctrl+Space opens the Variety wallpaper selector**, the same key as on ohmychadwm, every X11 TWM
  and the full desktops (Erik: "should be on all wayland"). Alt+W no longer opens it: Super+Ctrl+Space is the
  only selector key now. Ctrl+Alt+W (fastfetch-tweak-tool) is unchanged.
- `bind=SUPER+CTRL,Space`.

### Files Modified
- `etc/skel/.config/mango/config.conf`
- `etc/skel/.config/mango/keybindings.txt`

## 2026.12.20

### What Changed
- **Super+Ctrl+Shift+G opens the Gaming Tweak Tool.** The key runs `gaming-tweak-tool`; when the paid Premium is installed the same command opens Premium. It sits next to Super+Ctrl+S (kiro-keybindings) and is listed in the keybindings cheatsheet.

### Technical Details
- Added in the same syntax as the existing `kiro-keybindings` (Super+Ctrl+S) binding, directly after it; no existing Super+Ctrl+Shift+G binding was present. Cheatsheet line: `super + ctrl + shift + g  gaming-tweak-tool (Steam, GameMode, game tweaks)`.

### Files Modified
- `etc/skel/.config/mango/config.conf`, `etc/skel/.config/mango/keybindings.txt`

## 2026.12.08

### What Changed
- **Config folder created at login** when it is missing (a desktop installed after the user was made never got it from skel), through kiro-seed-config from kiro-system-files.
- Keys from ohmychadwm; app menu with leftwm's rofi launcher and a bar icon.
- Keyboard follows the layout picked in the installer; workspace keys work on Belgian AZERTY.
- Super+Ctrl+L opens the lock-screen wallpaper picker; brightness keys limited to the backlight.

### Technical Details
- Promoted from the testing twin kiro-mango-nemesis (c995749): its tested files copied in, not merged, so the twin's docs and package name stay there.
- Tested on the twin on picard and riker (logins as new and existing users, break test, ATT install test 2026-12-08).

### Files Modified
- `etc/skel/.config/mango/config.conf`
- `etc/skel/.config/mango/keybindings.txt`
- `etc/skel/.config/mango/rofi/colors.rasi`
- `etc/skel/.config/mango/rofi/launcher2.rasi`
- `etc/skel/.config/waybar/config-mango.jsonc`
- `usr/bin/kiro-mango-session`

## 2026.12.02

### Mango starts without the red error bar again

**What Changed.** mango 0.19.6 (Arch extra, 30 November) renamed 16 settings, and Kiro Mango still used the old names, so every login opened a red "error in config.conf" bar at the top of the screen and the borders, gaps, colours and tag layouts fell back to mango's defaults. Found on picard. The settings now use the new names, and the Kiro Mango session renames them once in an existing `~/.config/mango/config.conf`, so users who already have the edition are fixed at their next login without losing their own changes. The original file stays next to it as `config.conf.pre-0.19.6`.

**Technical Details.** Renamed: `borderpx` → `border_px`, `gappih`/`gappiv`/`gappoh`/`gappov` → `gap_inner_horizontal`/`gap_inner_vertical`/`gap_outer_horizontal`/`gap_outer_vertical`, `smartgaps` → `smart_gaps`, `rootcolor`/`bordercolor`/`focuscolor`/`urgentcolor` → `root_color`/`border_color`/`focus_color`/`urgent_color`, `default_mfact` → `default_master_factor`, `default_nmaster` → `default_master_count`, `sloppyfocus` → `sloppy_focus`, `numlockon` → `numlock_on`, `disable_while_typing` → `trackpad_disable_while_typing`, `tagrule` → `tag_rule`. The list comes from `mango -p` (the new config check), which flagged exactly these 16 and nothing else; all bind actions are still valid. `kiro-mango-session` runs an anchored `sed -i.pre-0.19.6` only when an old key is present, so it runs once. `set-theme.sh` rewrites the four colour lines under their new names. Tested on picard: the old config gives `mango -p` rc=1, the migrated one rc=0 and is byte-identical to the new `/etc/skel` file; a second run changes nothing.

**Files Modified.** `etc/skel/.config/mango/config.conf`, `etc/skel/.config/mango/scripts/set-theme.sh`, `usr/bin/kiro-mango-session`, `CLAUDE.md`, `CHANGELOG.md`

## 2026.11.01

### The waybar clock follows the system language

**What Changed.** The clock in the bar showed English day and month names ("Sun 01 Nov") on every system, whatever language was chosen. It now uses the system's date format, so a French system shows "dim. 01 nov.". Found in the KiroTux language test on a French and a Japanese install.

**Technical Details.** waybar formats the clock with C++ `std::format`, which ignores the locale for `%a`/`%b` unless the format carries the `L` flag: `{:%a %d %b  %H:%M}` → `{:L%a %d %b  %H:%M}`. waybar takes the language from `LC_TIME`, which Calamares writes from the region chosen at install. Tested live on a wayfire install: `L` + `LC_TIME=fr_FR.UTF-8` gave "dim. 01 nov.", either one alone stayed English. Only `/etc/skel` changes, so existing users keep their own `~/.config/waybar` (run `skell` or add the `L` by hand).

**Files Modified.** `etc/skel/.config/waybar/config-mango.jsonc`, `CHANGELOG.md`

## 2026.10.23

### What Changed

- **Variety + recolour works on every wallpaper, with the right colours.** Same two fixes as kiro-wayfire 26.10-12:
  - The theme now uses **pywal16** (`python-pywal16`), the maintained fork of pywal. The old pywal 3.3 (archived
    upstream) gave up on flat wallpapers with few colours and then nothing was recoloured (about 1 in 25 Variety
    wallpapers). `set-theme.sh` is unchanged.
  - Alt+Shift+N, Alt+Shift+P, Alt+Shift+T and Alt+Shift+F wait 3 seconds instead of 1 before asking Variety for the
    new wallpaper: after 1 second Variety could still report the previous one, so the colours lagged one wallpaper
    behind. New installs only; existing users can change `sleep 1` to `sleep 3` in their `~/.config/mango/config.conf`.

### Technical Details

- pywal 3.3's imagemagick backend needs 16 distinct colours and exits 1 when it can't find them; `set-theme.sh` runs
  under `set -e`, so it stopped before waybar and the borders. The package dependency (KIRO-PKG-BUILD-APPS
  PKGBUILD) moves to `python-pywal16`, built from its AUR recipe into nemesis_repo. It `provides`/`conflicts`
  `python-pywal`, so an update replaces the old package. Both fixes were tested on wayfire on bare metal.

### Files Modified

- `etc/skel/.config/mango/config.conf`

## 2026.10.10

### What Changed
- Source repo moved from `~/KIROTUX/kiro-mango` to `~/KIRO/kiro-mango` and its recipe to `~/KIRO-PKG-BUILD-APPS/kiro-mango`: ATT installs it from nemesis_repo, so it is a Kiro package, not KiroTux-only. Paths and links in the docs follow. The package itself is unchanged.

### Files Modified
- `CLAUDE.md`, `CHANGELOG.md`

## 2026.09.05

### What Changed
- **Print now leaves a file behind.** The screenshot binds ran `grim … | wl-copy`, which put the
  image on the clipboard and nowhere else — no file, no notification, so the key looked dead next to
  chadwm's scrot bind that writes into `~/Pictures`. Both binds now call the shared
  `kiro-screenshot region` / `kiro-screenshot screen`, which saves a timestamped PNG in
  `~/Pictures/Screenshots`, still copies to the clipboard, and notifies with a thumbnail.

### Technical Details
- The helper is `/usr/bin/kiro-screenshot`, shipped by `kiro-wayland-dotfiles` — already a dependency
  of this package. The same clipboard-only line had been copy-pasted into twelve editions, so it now
  lives in exactly one place instead of being fixed twelve times.
- `mango/config.conf`: `bind=NONE,Print,spawn,kiro-screenshot region`. The old `sh -c` wrapper is
  dropped — mango passes the rest of the line as the command, as `spawn,rofi -show drun` already does.
- **Build `kiro-wayland-dotfiles` first**: it provides the binary this edition's binds call.

### Files Modified
- `etc/skel/.config/mango/config.conf`
- `etc/skel/.config/mango/keybindings.txt`

## 2026.07.09

### Fix README greeter instruction (pointed at the broken session entry)

**What Changed**
- The install section told users to "Pick **mango** at the greeter" — that is
  upstream mangowm's own `Mango` session, which has **no autostart wired up**
  (black screen: no waybar/wallpaper/theming). Corrected to **Kiro Mango**, the
  session this package ships (`Name=Kiro Mango`), with a note warning off the
  plain `Mango` entry — matching the CLAUDE.md/CHANGELOG guidance that already
  documented this failure mode.

**Files Modified**
- `README.md`

## 2026.07.07

### Keyboard: US default + Alt+Shift layout toggle

**What Changed**
- Flipped the layout order `be,us` → **`us,be`**: US QWERTY is now the default at login, Belgian AZERTY the secondary layout.
- Added **`grp:alt_shift_toggle`** to the xkb options (now `grp:alt_shift_toggle,compose:caps`) so **Alt+Shift** switches `us`↔`be`. Before, the second layout was loaded but had no switch key — unreachable.

**Technical Details**
- `grp:alt_shift_toggle` matches the CachyOS Calamares reference (`keyboard/Config.cpp` defaults the group switcher to it when a second layout exists). `compose:caps` (Caps = Compose) unchanged. `xkb_rules_layout` / `xkb_rules_options` in `config.conf`.

**Files Modified**
- `etc/skel/.config/mango/config.conf`

## 2026.07.03

### What Changed
- **Hid upstream mangowm's plain "Mango" session so it can't be picked by mistake.** Debugging
  picard live (real metal): black screen with cursor, keybindings working, no waybar and no
  wallpaper. Root cause was **the wrong session entry**: two mango entries appear in the greeter —
  our "Kiro Mango" (`kiro-mango-session` → `mango -s autostart.sh`) and upstream mangowm's plain
  "Mango" (`Exec=mango`, no autostart). Booting the plain one starts mango with no autostart, so
  `config.conf` loads (keybinds work) but `autostart.sh` never runs (no waybar/wallpaper). Now only
  "Kiro Mango" is selectable.

### Technical Details
- `/usr/share/wayland-sessions/mango.desktop` is owned by the `mangowm` package (a hard dependency),
  so it can't be deleted — pacman restores it on every mangowm upgrade. Instead we stamp
  `NoDisplay=true` onto it (greeters filter those out):
  - `usr/bin/kiro-mango-hide-upstream-session` — idempotent `sh` helper that appends `NoDisplay=true`
    if absent.
  - `usr/share/libalpm/hooks/kiro-mango-hide-upstream-session.hook` — PostTransaction hook triggered
    on the upstream `mango.desktop` path; re-applies after every mangowm install/upgrade so it can't
    regress.
  - `kiro-mango.install` — `post_install`/`post_upgrade` run the helper directly (the hook does not
    fire when mangowm is already installed, i.e. not part of the transaction); `post_remove` strips
    the `NoDisplay=true` line back out (our helper is gone by then, so it's done inline).
  - All paths idempotent (grep guard), so the hook + scriptlet running in the same transaction can't
    double-append.
- Corrected the stale `config.conf` header comment that claimed "mango runs it on start" — mango has
  no in-config autostart; the `kiro-mango-session` wrapper passes it via `mango -s`.

### Files Modified
- [usr/bin/kiro-mango-hide-upstream-session](usr/bin/kiro-mango-hide-upstream-session) (new)
- [usr/share/libalpm/hooks/kiro-mango-hide-upstream-session.hook](usr/share/libalpm/hooks/kiro-mango-hide-upstream-session.hook) (new)
- [etc/skel/.config/mango/config.conf](etc/skel/.config/mango/config.conf)
- [../KIROTUX-PKG-BUILD/kiro-mango/kiro-mango.install](../KIROTUX-PKG-BUILD/kiro-mango/kiro-mango.install) (new)
- [../KIROTUX-PKG-BUILD/kiro-mango/PKGBUILD](../KIROTUX-PKG-BUILD/kiro-mango/PKGBUILD)

## 2026.07.02

### What Changed
- **Moved `/etc/dconf/profile/user` + `/etc/dconf/db/local.d/00-kiro.conf` to
  `kiro-wayland-dotfiles`.** All 9 Kiro Wayland editions had shipped identical copies of these
  files, which conflicted in pacman whenever two editions were installed on the same machine.
  Settings unchanged — now owned once in the shared package (already a dependency here).

### Files Modified
- `etc/dconf/` (removed, moved to `kiro-wayland-dotfiles`)

## 2026.07.01

### What Changed
- **Added Variety wallpaper-rotator autostart + keybinds.** `variety` (configured by
  `kiro-variety-config`) now autostarts alongside the existing static `swaybg` wallpaper. Ported
  the ohmychadwm `keybindings.txt` scheme (alt+N/P/T/F/arrows/Up/Down/W): next/previous/trash/
  favorite/pause/resume/selector, plus alt+shift+N/P/T/F/U combos that also trigger this edition's
  `set-theme.sh` pywal recolor (waybar/mako/mango border colours). `variety` +
  `kiro-variety-config` added to `depends=()`.

### Technical Details
- Verified no existing bare-Alt binds collided with alt+n/p/t/f/w/arrows before adding — `super+N`
  is already used for "switch layout" but that's a different modifier chord from bare `alt+N`.
- Per this edition's known limitation (no live IPC reload), mango's own border colours from the
  recolor combos still only apply on Super+Shift+R or next login — same caveat as `set-theme.sh`
  always carried; waybar/mako still reload live via the existing SIGUSR2/makoctl signals.
- **Fixed autostart.sh never actually running.** Found live on picard: no waybar, mako, nm-applet,
  variety, or hypridle at all after login. Root cause — unlike every other KIROTUX compositor,
  mango has no in-config exec mechanism; the startup script must be passed via `mango -s
  <command>` (confirmed via `mango --help`), and upstream `mangowm`'s own `.desktop` session entry
  just does `Exec=mango` with no `-s` flag. Fixed by shipping this package's own session entry:
  `usr/bin/kiro-mango-session` (a wrapper — `.desktop` `Exec=` is parsed as a literal argv, so
  `$HOME` is never expanded, same pattern as `exec-ohmychadwm`/`kiro-dwl-session`) +
  `usr/share/wayland-sessions/kiro-mango.desktop` (`Name=Kiro Mango`, distinct from upstream's
  plain `Mango` entry to avoid a file-ownership conflict).

### Files Modified
- [etc/skel/.config/mango/config.conf](etc/skel/.config/mango/config.conf)
- [etc/skel/.config/mango/autostart.sh](etc/skel/.config/mango/autostart.sh)
- [etc/skel/.config/mango/keybindings.txt](etc/skel/.config/mango/keybindings.txt)
- [usr/bin/kiro-mango-session](usr/bin/kiro-mango-session) (new)
- [usr/share/wayland-sessions/kiro-mango.desktop](usr/share/wayland-sessions/kiro-mango.desktop) (new)
- [CLAUDE.md](CLAUDE.md)
- [../KIROTUX-PKG-BUILD/kiro-mango/PKGBUILD](../KIROTUX-PKG-BUILD/kiro-mango/PKGBUILD)

## 2026.06.30

### What Changed
- **Initial config package** for the Kiro mango edition — the **animated tiling** member of the
  KIROTUX Wayland line. mangowc is a dwl-lineage wlroots compositor whose identity is smooth
  animations + blur, with a clean runtime config file.
- Built on the shared `kiro-wayland-dotfiles` base (mako, hyprlock/hypridle, waybar style/colors);
  ships only its `mango/` config + `waybar/config-mango.jsonc`.
- **pywal theming** including mango's borders — `set-theme.sh` fans the palette to waybar, mako, and
  the `config.conf` colour lines.

### Technical Details
- `etc/skel/.config/mango/config.conf` — mango's `key=value` + `bind=MODS,key,action` runtime config.
  Animations + blur on (the edition's identity), Tokyo Night, `be,us` + compose:caps. Kiro SUPER
  grammar on mango's dwm/tag model: app launchers (CTRL+ALT + SUPER+F1..F12), `view`/`tag`/`tagsilent`
  for the 9 tags, `focusdir`/`exchange_client`, `toggleoverview` (Super+Tab), `kiro-keybindings` on
  Super+Ctrl+S. Reload with Super+Shift+R.
- `autostart.sh` (executable, mango runs it) launches `env GTK_A11Y=none waybar -c config-mango.jsonc`,
  mako, swaybg, hypridle, polkit, nm-applet, set-theme.
- waybar uses `wlr/taskbar` (mango has no native waybar workspace module); the bar style.css/colors.css
  come from `kiro-wayland-dotfiles`.
- Compositor `mangowm` resolves from **cachyos** — **nothing built into `nemesis_repo`**.

### Files
- `etc/skel/.config/mango/{config.conf,autostart.sh,keybindings.txt,bg/kiro.jpg,scripts/{set-theme.sh,import-gsettings.sh}}`
- `etc/skel/.config/waybar/config-mango.jsonc`
- `README.md`, `CLAUDE.md`, `up.sh`, `setup.sh`, `.gitignore`, `kiro.jpg`

### Not yet verified
- The mango config is **not validated on a real mangowc boot** (not installed on the build box) —
  confirm `config.conf` keys (`xkb_rules_options`, `tagsilent`, `bind=`/`mousebind=` syntax) against
  the mango wiki and a real session. mango auto-runs `~/.config/mango/autostart.sh` — verify the path.
- `kiro-keybindings` / `/kiro-create-keybindings` need **mango** added to their WM-detection table.
