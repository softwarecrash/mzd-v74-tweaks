# Widescreen

Widescreen version **1.1.0** for Mazda CMU **74.00.324**.

Compensates for horizontal stretching of the Mazda Connect interface on aftermarket **10.25-inch** and **12.3-inch** widescreen displays using a condensed font (*Saira ExtraCondensed*) and icon scaling.

## Features

- **Crisp, undistorted text**: Installs *Saira ExtraCondensed* fonts into `/jci/fonts/` and `/jci/fonts/CHN/` so text looks natural on wide screens.
- **Properly proportioned icons**: Applies horizontal scaling (`scaleX(0.67)` on main menu icons and `scaleX(0.63)` on bottom bar, status bar, and notification icons) via `/jci/gui/common/css/widescreen.css`.
- **Scaled boot and transition animations**: Replaces stock startup, loop, transition, and exit animations and the Mazda logo in `/jci/resources/` with widescreen-scaled versions.
- **Optional LVDS handshake fix (`lvds_handshake_fix`, default off)**: Prevents 1–2 minute boot animation freezes (`TranLogoEnd` stuck on screen), 15-second `ACC OFF` Delay/Ending Screen timeouts, 10.5-second Delay → Standby timeouts, and background UART retry/log spam on aftermarket LVDS displays when UART mode handshakes fail. Uses an `LD_PRELOAD` shim (`lvds-handshake-fix.so`) on `system_mazda_my14` without modifying `/jci/system/svcjciblmsystem.so` or `/jci/lvds/lvds_service`.

## Compatibility

- Designed for aftermarket **10.25-inch** and **12.3-inch** widescreen displays (not needed on factory 7-inch or 8-inch 16:9 screens).
- For Android Auto or Apple CarPlay scaling on widescreen displays, also configure **Android Auto Mod** (`resolution_par`) or **CarPlay Display**.

## Installation and removal

- **Install**: Select **Widescreen** in the MZD Tweaks installer and choose **Install**. Restart the CMU to apply.
- **Uninstall**: Select **Uninstall** in the installer and restart the CMU to restore stock `/jci/gui/index.html` and `/jci/resources/` animations/logo, and remove the added CSS and font files.

## Installed files and diagnostics

- **Fonts**: `/jci/fonts/` and `/jci/fonts/CHN/` (`SairaExtraCondensed-Regular.ttf` as `normal`, `SairaExtraCondensed-Medium.ttf` as `bold`) so CMU Opera loads them natively.
- **Stylesheet**: `/jci/gui/common/css/widescreen.css`
- **Patched file**: `/jci/gui/index.html` — loads `common/css/widescreen.css` on boot and adds `class="widescreen"` to `<body>` so other tweaks can target `body.widescreen`.
- **Animations and logo**: `/jci/resources/newLoopLogo.ivf`, `/jci/resources/LoopLogo.ivf`, `/jci/resources/ExitLogo.ivf`, `/jci/resources/TranLogo.ivf`, `/jci/resources/TranLogoEnd.ivf`, and `/jci/resources/Mazda.png` (verified against 74.00.324 OEM MD5 checksums, backed up as `.org`, and replaced from `assets/animations/`).
- **Optional LVDS handshake fix** (when `Install LVDS handshake fix` is enabled):
  - **Shim**: `/tmp/mnt/data_persist/mzd-tweaks/shims/widescreen/lvds-handshake-fix.so`
  - **Loader configs**: `LD_PRELOAD` on `system_mazda_my14` in `/jci/sm/sm.conf` and `/jci/sm/sm_WCP.conf` (backed up as `.org`)
  - **Runtime log**: `/tmp/lvds-handshake-fix.log` (tmpfs, capped at 32 KB)
- **Action reports**: Saved on the USB drive under `reports/widescreen/<action>-<timestamp>-<unique>/`.

## Credits and license

- Author: `@piotrmocko`
- License: [CC BY-NC-SA 4.0](../../../LICENSE) (non-commercial use only).
