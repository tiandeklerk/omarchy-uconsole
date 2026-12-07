# Plan: Qt 6.12 broke the Omarchy shell (black bar, black Super+Space menu)

Status: **diagnosed, hot-fixed on one device, permanent fix not yet in the build.**
Written 2026-12-08 from a session on the uConsole itself (`ts-clockwork`).

## Symptom

After a routine `pacman -Syu` on 2026-12-03 (Qt 6.11.2 → 6.12.1, quickshell
0.3.1 → 0.3.2):

- The top bar is solid black but still responds to clicks.
- Super+Space (the Omarchy menu) opens as a black rectangle.
- The lock screen, OSD, notifications and tooltips draw black too.
- Battery/charging looked broken, but only because the bar could not draw the
  indicator. The AXP charger was fine (`/sys/class/power_supply/axp22x-ac/online` = 1).

## Root cause

Qt 6.12's `QtQuick` module ships a new built-in QML `Color` type
(`QQuickColor`: `rgba`, `hsla`, `blend`, `darker`, `lighter`, ...). Omarchy's
shell has its own `Color` singleton in `qs.Commons` (`shell/Commons/qmldir`:
`singleton Color 1.0 Color.qml`) that carries the theme palette. Under Qt 6.12
the bare name `Color` resolves to Qt's type, **regardless of import order**, so
`Color.bar`, `Color.background`, `Color.tooltip`, `Color.shellValues` are all
`undefined` and every themed surface falls back to black.

Proven on-device with a minimal quickshell config:

| Reference | Result under Qt 6.12.1 |
|---|---|
| `import QtQuick; import qs.Commons` → `Color` | `QQuickColor` (Qt's), `Color.background` undefined |
| same, imports swapped | still `QQuickColor` |
| `import qs.Commons as C` → `C.Color.background` | `#101315` (works) |
| singleton renamed `ThemeColor` in qmldir | works |

Shell log signature (`quickshell log -p /usr/share/omarchy/shell`):

```
WARN scene: @plugins/bar/Bar.qml[66:3]: Unable to assign [undefined] to QColor
WARN scene: @Ui/PanelToolTip.qml[21:-1]: TypeError: Cannot read property 'text' of undefined
WARN scene: @Commons/Border.qml[25:-1]: TypeError: Cannot read property 'menu.border-alpha' of undefined
```

### Red herring (fixed anyway)

ALARM's `extra/quickshell 0.3.2-1` was built against Qt **6.12.0**; the system
has **6.12.1**. Quickshell warns:

```
Quickshell was built against Qt 6.12.0 but the system has updated to Qt 6.12.1
without rebuilding the package.
```

This is a real ABI risk (quickshell uses Qt private API) but it is **not** what
made the shell black. Rebuilding quickshell alone did not fix the colours. On
the device quickshell was rebuilt from the Arch packaging repo as
`0.3.2-1.1` (pkgrel bumped so `-Syu` does not downgrade it to the mismatched
repo build).

## Upstream status

Fixed upstream by qualifying every palette reference as `Commons.Color`
(omacom/omarchy PR #14553; issues #14548, #14560, #15134, #17090; mac port
omarchy-mac #709). Checked against the tags on 2026-12-08:

| Tag | bare `Color.` in `shell/plugins/bar/Bar.qml` | `Commons.Color` |
|---|---|---|
| v4.0.1 (what this image built) | 10 | 0 |
| v4.0.4 | 10 | 0 |
| **v4.0.5** (first fixed) | 0 | 10 |
| v4.0.6, v4.5.0, v4.6.0 | 0 | 10+ |

Upstream `qmldir` still registers `singleton Color`; the fix is the qualified
import, not a rename.

## How this image ended up on v4.0.1

- `config/build.env` pins `OMARCHY_REF=v4.0.1`, but that pin only drives
  **package-list triage** (`bin/triage-packages.sh` clones Omarchy at that tag).
- The `omarchy` **package** is built from `omacom-io/omarchy-pkgs`, which
  `stages/30-omarchy/build-packages.sh` and `bin/triage-packages.sh` clone
  **unpinned** (`--depth 1`, default branch). At build time that PKGBUILD was
  v4.0.1. Today it is `_tag='v4.6.0'`, `pkgrel=2`.
- So a rebuild today would silently produce v4.6.0 while triaging against the
  v4.0.1 package lists: the two pins can drift apart. That is a separate
  reproducibility bug worth fixing alongside this.
- Devices never receive Omarchy package updates on their own: the device's
  `[omarchy]` repo (`pkgs.omarchy.org/aarch64`) carries only
  `omarchy-keyring`. A device stays on whatever Omarchy version the image shipped
  until someone installs a newer self-built package.

## Plan

### 1. Permanent fix in the build (do this)

1. Pin `omarchy-pkgs` to a commit whose `omarchy` PKGBUILD is **≥ v4.0.5**, and
   make that the single source of truth:
   - add `OMARCHY_PKGS_REF` to `config/build.env`;
   - check it out in `stages/30-omarchy/build-packages.sh` and
     `bin/triage-packages.sh` instead of `--depth 1` default branch;
   - derive or assert `OMARCHY_REF` == the PKGBUILD's `_tag`, and fail the
     build if they disagree.
2. Choose the target version. Minimum v4.0.5 (smallest jump from v4.0.1). v4.6.0
   is current but is a much larger jump: re-run `bin/triage-packages.sh`,
   review `packages/triage.tsv` and `docs/03-not-included.md` for new
   packages, and re-check the `omarchy` port patches in
   `build-packages.sh` (limine/snapper/btrfs depends) still apply.
3. Rebuild `omarchy` + `omarchy-settings` (they must carry identical
   `_tag`/`_commit`/`pkgver`).
4. Quickshell: keep using ALARM's package, but add a guard (see step 3) so a
   Qt/quickshell ABI mismatch is caught. If ALARM still ships quickshell built
   against an older Qt at build time, rebuild it in stage 30 (the Arch
   PKGBUILD from `gitlab.archlinux.org/archlinux/packaging/packages/quickshell`
   builds unmodified on aarch64; ~20 min native on a CM5).

### 2. Existing devices (already flashed with v4.0.1)

Two options; the first is already in place on `ts-clockwork`:

- **Interim hot-fix (tested):** `scripts/qt612-color-fix/` in this branch.
  `omarchy-qt612-color-fix` renames the singleton to `ThemeColor` in
  `qmldir` and rewrites the 232 bare `Color.` references across 54 files of
  `/usr/share/omarchy/shell`. It is idempotent and **self-disabling**: it exits
  without changes if `qmldir` no longer has `singleton Color` or if qualified
  `X.Color.` usage is present (i.e. upstream's fix). The pacman hook reruns it
  after any install/upgrade of `omarchy`. Tested: applied to a pristine v4.0.1
  shell copy, the output is byte-identical to the hand-patched shell that is
  running fine on the device; a second run no-ops.

  Install (as root):
  ```bash
  install -Dm755 scripts/qt612-color-fix/omarchy-qt612-color-fix /usr/local/bin/
  install -Dm644 scripts/qt612-color-fix/omarchy-qt612-color-fix.hook /etc/pacman.d/hooks/
  /usr/local/bin/omarchy-qt612-color-fix && omarchy restart shell   # restart as the user
  ```
- **Proper fix:** install the rebuilt `omarchy`/`omarchy-settings` ≥ v4.0.5
  packages from step 1. The hook then detects the upstream fix and does nothing,
  and can be removed:
  `rm /etc/pacman.d/hooks/omarchy-qt612-color-fix.hook /usr/local/bin/omarchy-qt612-color-fix`.

Do **not** ship the hook in new images built at ≥ v4.0.5; it would be dead code.

### 3. Guard rails (so this class of break is caught next time)

- `bin/uconsole-sweep.sh`: add checks on the running shell log:
  - `bad` if `quickshell log -p /usr/share/omarchy/shell` contains
    `Unable to assign [undefined] to QColor` or `Cannot read property .* of undefined`
    from `@Commons`/`@Ui`/`@plugins` (shell palette broken);
  - `bad` if it contains `was built against Qt` (quickshell/Qt ABI mismatch).
- `bin/verify-image.sh`: assert the installed `omarchy` version ≥ 4.0.5, or
  more generally that `shell/` has no bare `Color.` references while Qt ≥ 6.12
  is installed. Cheap grep:
  `grep -rqE '(^|[^A-Za-z0-9_."/])Color\.[a-z]' --include=*.qml usr/share/omarchy/shell`.
- Add the fact to `CLAUDE.md` "Hard-won facts": *Qt 6.12 shadows bare `Color`
  in QML; a black-but-clickable bar means the palette singleton is undefined,
  not a rendering/GPU problem.*

### 4. Verification

On a device after the fix:

```bash
quickshell log -p /usr/share/omarchy/shell | grep -cE 'of undefined|to QColor'   # expect 0
quickshell log -p /usr/share/omarchy/shell | grep 'built against Qt'              # expect nothing
pacman -Q omarchy quickshell qt6-base qt6-declarative
```

Visually: bar in theme colours, Super+Space menu readable, lock screen themed,
battery indicator visible.

## Device state as of 2026-12-08 (`ts-clockwork`)

- `omarchy 4.0.1-1` (self-built), shell hot-patched via the `ThemeColor` rename.
  Backup of the unpatched shell: `/usr/share/omarchy/shell.bak-qt612`.
- `quickshell 0.3.2-1.1` (rebuilt locally against Qt 6.12.1; build tree in
  `~/build/quickshell`).
- Pacman hook installed if the user ran `~/build/omarchy-qt612-fix/install-hook.sh`.
- Sleep work (CM5 suspend-to-RAM) is a separate plan; not covered here.
