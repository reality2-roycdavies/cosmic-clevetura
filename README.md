# Clevetura TouchOnKeys for COSMIC

Configure a compatible Clevetura keyboard from the COSMIC panel. Adjust touch sensitivity and tap gestures, assign actions to the left and right sliders, and control backlighting and battery saving.

![Clevetura TouchOnKeys settings in COSMIC Extras](screenshots/settings-inline.png)

## Requirements

- A compatible TouchOnKeys keyboard. The included USB rule targets the CLVX S (`36f7:5755`).
- The COSMIC desktop, a current stable Rust toolchain (1.93 or later), Git and [just](https://github.com/casey/just).
- USB HID access or Bluetooth LE support with BlueZ. Cargo fetches the shared [clevetura-cli library](https://github.com/reality2-roycdavies/clevetura-cli) during the build.

On Debian, Ubuntu or Pop!_OS, install the build dependencies with the following command.

```sh
sudo apt install build-essential git pkg-config just libwayland-dev libxkbcommon-dev libssl-dev libudev-dev libdbus-1-dev
```

## Build and install

```sh
git clone https://github.com/reality2-roycdavies/cosmic-clevetura.git
cd cosmic-clevetura
just build-release
```

Review the [USB access rules](resources/99-clevetura.rules) before installing. The install recipe copies the applet, icons and registration to your user account. It also uses `sudo` to install a system-wide udev rule that grants all local users read and write access to matching USB and HID devices.

```sh
just install-local
```

Ensure `~/.local/bin` is on your desktop session’s PATH. In **COSMIC Settings → Desktop → Panel**, open the applet configuration and add **Clevetura TouchOnKeys**.

## Settings and detection

Open Settings from the applet, or run `cosmic-clevetura --settings`. This opens [COSMIC Extras](https://github.com/reality2-roycdavies/cosmic-applet-settings) when available. Use `cosmic-clevetura --settings-standalone` to open the separate window directly.

The shared backend saves preferences in `~/.config/clevetura/config.json` by default. To check whether the keyboard is visible over USB, reconnect it after installing the rule and run `cosmic-clevetura --detect`. For Bluetooth LE, run `cosmic-clevetura --ble-scan`.

## Uninstall

Remove the applet from the panel and run `just uninstall-local` from this checkout. The recipe leaves your preferences and `/etc/udev/rules.d/99-clevetura.rules` in place. Other Clevetura tools may share them.

## Licence

[MIT](LICENSE)
