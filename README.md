# COSMIC Issues

This document is a list of issues I've encountered moving to the COSMIC Desktop Environment on NixOS.

I'm putting this together to keep track of the problems and solutions as a reminder to myself and as a guide for others.

## Issues

A list of issues I've noticed in COSMIC:

### Window Management and Navigation

- Auto maximize windows (Tiling mode?)
- Toggle window between screens, or move with wrap around
- Run-or-raise (does the rust CLI app work?)
- Switch between windows of the frontmost app
- Move to open app via keybinding (run-or-raise)
- Keybinding to hide/minimize the current window and/or app

### Applet Issues

- Scrollable menus in app right click window
- Battery pecent in status bar
- Issues setting volume and screen brightness
  - Screen brightness doesn't work for external monitors
  - Volume doesn't seem to set correctly for bluetooth from menu slider or hardware keys
  - Volume adjustments work in the prefs but not via keybindings or in applet slider. The applet started working again after restarting the panel due to rearranging the applet order.
  - Volume setting is not reflected correctly in applet
- Some applets disappear after changing the order of the rest
  - Keyboard language
  - Open Snitch
- Some apps are showing up as duplicates in the applications applet
- Settings link doesn't work in the power applet

### Display Management

- Turning off the internal display loses all screen positioning and magnification info when it's turned back on.

### Key Bindings

- Be able to edit existing custom keybindings (not just the keys)
- Window list in the App Tray fails on both the horizontal, graphical view as well as vertically in the right-click initiated window when there are a lot of windows. Neither is scrollable.

### Zoom and Rendering

- Cursor renders at incosistent size depending on app (fine in VSCodium, rather large elsewhere)
- Search hits in keyboard prefs disappear after setting new key command

### Notifications

- Clicking the screenshot notification should reveal the screenshot in the Files app

### Settings Issues

- Languages/Regions not showing up in prefs

### Screen Capture

- Screen capture by window is incosistent: When clicking window mode all windows disappear. Worked at home with dual monitors. Didn't work at HeatSync on only the laptop.
- Need to be able to auto-hide the screen capture tools during selection drag or be able to drag the tools to a different location. The tools obscure part of the screen making selection difficult.
- Feature request: OCR in the screen capture tool

## Fixed Issues

Fixes I've found for some issues with COSMIC:

### Cannot bind individual function keys

Function keys can be bound without a modifier, just not via the graphical system settings app. Setup the binding in system prefs, then remove the modifier in `~/.config/cosmic/com.system76.CosmicSettings.Shortcuts/v1/custom`.

```ron
    (
        modifiers: [],
        key: "F12",
        description: Some("Recordbox"),
    ): Spawn("/path/to/recordbox"),
```

### Some apps drawing too big

#### Firefox

In `about:config` set `browser.display.os-zoom-behavior = 0`

#### Electron

The programs and how they can be made to render at the correct size.

- Signal:
  - `signal-desktop --force-device-scale-factor=1 --enable-features=UseOzonePlatform --ozone-platform=wayland`
  - `ELECTRON_OZONE_PLATFORM_HINT=wayland signal-desktop --force-device-scale-factor=1`
- VSCodium: `ELECTRON_OZONE_PLATFORM_HINT=wayland codium --force-device-scale-factor=1`
- Freetube: `ELECTRON_OZONE_PLATFORM_HINT=wayland freetube --force-device-scale-factor=1`

#### Rust GTK4

Not sure how to fix these yet.

- Recordbox (Not Electron, Rust, GTK4 I believe)
- Pika backup
