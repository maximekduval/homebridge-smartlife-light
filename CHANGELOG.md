# Changelog

## 0.4.0

- Star projector: the main tile is now the nebula, on/off included. The separate *Nebula* switch is gone (Homebridge removes it from the Home app), so the nebula and the stars each have one slider that switches them on and off independently. Moving the nebula or the stars slider up while the lamp is off also brings the other one back as it was. Switching off the last of the two that is on switches the lamp off, so the rotation stops too.
- *All* is now a power switch, like the one of the Smart Life app: it shows the lamp's main power, and switching the lamp back on brings the nebula and the stars back as they were instead of switching everything on. The rotation keeps its speed, as the lamp does by itself. What it brings back is kept in Homebridge's cache, so it survives a restart.

## 0.3.1

- A feature that needs the lamp to be powered (`powerOn`) is shown as off while the lamp is off. The rotation of a star projector no longer shows its remembered speed when everything is switched off; the speed itself is kept, so the rotation resumes where it was.
- Removed the fixed colour of 0.3.0: the Home app shows a colour picker as soon as a light has a hue, which did nothing for the stars. The stars tile is a plain slider again, and the hue and saturation that 0.3.0 had stored on it are removed.

## 0.3.0

- Fixed colour for a `light` extra (`hue`, `saturation`): the Home app tints the tile and the slider with it. The stars of a star projector are always green, so their slider is now green.
- Master switch: a new `all` type of extra, and an *All* tile for star projectors. It shows "on" only when the lamp and every extra are on, and one tap switches everything on (the rotation resumes at its previous speed) or off. The Home app opens a list instead of toggling when a lamp has several tiles, so there was no one-tap way to switch the whole lamp.

## 0.2.0

- Extra controls: switches, lights with an intensity and fans (speed) exposed as additional tiles of a lamp, for features that are not plain light. Configurable per light with `extras`.
- Star projectors (Smart Star Projector, Nebula Glow...) are recognised automatically: *Stars* (on/off + intensity), *Nebula* (on/off) and *Rotation* (speed) tiles, and the main tile controls the colour of the nebula.
- `smartlife-light watch` takes labels: type what you just did in the app and press Enter, to tell which data point does what.
- Simpler settings form in the Homebridge UI (no empty light entry, no misplaced "Advanced" block).

## 0.1.0

First release.

- Wi-Fi lights of the Smart Life / Tuya Smart apps in Apple Home: on/off, brightness, white temperature and colour, depending on what the light supports.
- Local control over the LAN with its own implementation of Tuya protocols 3.3, 3.4 and 3.5 (checked against TinyTuya), automatic version detection, heartbeat and reconnection.
- Lights are found by their UDP announcements; the IP address is followed when it changes.
- `smartlife-light setup`: link a Smart Life account by scanning a QR code, save the lights and add the plugin to `config.json`.
- `smartlife-light scan`, `list`, `status`, `watch` and `set` to inspect and troubleshoot a light.
