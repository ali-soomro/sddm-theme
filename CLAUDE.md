# sddm-theme — Cutefish SDDM Login Theme

## Purpose
SDDM (Simple Desktop Display Manager) login theme for CutefishOS. QML-only theme with FishUI components, user list, session selection, and HiDPI support.

## Build
```bash
cmake -B build -DCMAKE_INSTALL_PREFIX=/usr && sudo cmake --install build
```

## Dependencies
None (install-only QML theme files)

## Structure
- `Main.qml` — main theme layout (351 lines)
  - Uses: QtQuick 2.12, FishUI 1.0, Cutefish.Accounts 1.0, Cutefish.System 1.0, SddmComponents 2.0
- `SessionMenu.qml` — session selection menu (GNOME vs Cutefish)
- `UserView.qml` — user list view
- `FishUIMenu.qml`, `FishUIMenuItem.qml` — FishUI menu components
- `theme.conf` — SDDM theme configuration
- `hidpi.conf` — HiDPI configuration → installs to `/etc/sddm.conf.d/`
- `sddm.conf` — SDDM configuration → installs to `/etc/`
- `system-shutdown-symbolic.svg` — shutdown icon
- `faces/` — user face icons directory
- `screenshot.png` — preview image

## Install Targets
- QML files → `/usr/share/sddm/themes/cutefish/`
- `hidpi.conf` → `/etc/sddm.conf.d/`
- `sddm.conf` → `/etc/`

## Qt5→Qt6 Migration Notes
- `cmake_minimum_version` bumped to 3.16
- QML uses FishUI (already ported to Qt6)

## Status
✅ Ported, built, installed, pushed (github.com/ali-soomro)

## Login Screen Relevance
This theme is critical for the end goal of selecting GNOME or Cutefish at the login screen. The `SessionMenu.qml` handles session selection. SDDM reads session `.desktop` files from `/usr/share/wayland-sessions/` and `/usr/share/xsessions/` — the `core` repo installs `cutefish-wayland.desktop` and `cutefish-xsession.desktop` there.
