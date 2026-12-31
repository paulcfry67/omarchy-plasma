# Plasma Option for Omarchy

_omarchy-plasma_

Adds a [**KDE Plasma (Wayland)**](https://community.kde.org/Plasma/Wayland) session alongside [Omarchy](https://omarchy.org)'s Hyprland desktop. On current Omarchy (greetd login screen), logging in always starts Plasma. On older versions (SDDM), you choose at the login screen. The Omarchy desktop stays installed. This adds Plasma next to it and fixes the rough edges that show up when the two share one user account.

I'm a long time Unix and Linux user here with two years of Arch Linux, btw. I am used to using the standard Windows key-bindings, and I admit that I just can't used to the tiling setup. So I always use the Plasma desktop which is easier for Windows users to slide into. This repo is just one way to get it working in Omarchy and get it working quickly.

There's not really anything original to me here. Developed and tested with help from Claude AI.

## What it does

| Step | Change |
|---|---|
| Snapshot | Creates a btrfs snapshot named "before omarchy-plasma" with snapper |
| Packages | Installs a lean Plasma set: `plasma-desktop konsole dolphin kscreen plasma-nm plasma-pa kde-gtk-config breeze breeze-gtk`, plus `kitty` (Omarchy's default terminal is foot). Use `--full` for `plasma-meta` instead |
| Login screen (greetd) | Keeps Omarchy's login screen but starts Plasma, using two wrappers in `/usr/local/lib/omarchy-plasma`. If Omarchy changes its login screen in a way the wrapper doesn't recognize, it falls back to the original |
| Login screen (SDDM, older Omarchy) | Adds `/etc/sddm.conf.d/zz-local.conf` to turn off auto-login, use the Breeze login theme (which has a session menu), and run the login screen on KWin so it scales correctly in virtual machines |
| Kitty | Gives kitty a title bar, borders and a 128×32 default size **in Plasma only**, via a per-desktop include |
| Kitty colors | Applies the "Adwaita Darker" kitty theme (configurable), because some Omarchy themes are near-monochrome |
| btop | Switches btop to the `TTY` theme so it uses the terminal's colors |
| Desktop | Points Plasma's desktop at its own `~/Desktop` folder. Omarchy registers your home folder as the desktop, so Plasma otherwise shows every folder in it |

Every step checks before changing anything, so it's safe to run more than once.

## Install

On a fresh or existing Omarchy machine:

```bash
git clone https://github.com/paulcfry67/omarchy-plasma.git
cd omarchy-plasma
./install.sh
```

Or in one line:

```bash
curl -fsSL https://raw.githubusercontent.com/paulcfry67/omarchy-plasma/main/install.sh | bash
```

Then reboot. With greetd, just log in and you're in Plasma. To go back to the Omarchy desktop, run `./uninstall.sh`, which leaves the Plasma packages in place.

With SDDM, open the session menu at the bottom-left of the login screen:

- **Plasma (Wayland)** gives you KDE.
- **Omarchy** gives you your normal Omarchy desktop.

Don't pick plain "Hyprland" or "Hyprland (uwsm)", because those skip Omarchy's session setup.

### Options

```
--full                 Install plasma-meta (complete Plasma) instead of the lean set
--kitty-theme NAME     Kitty color theme to apply (default: "Adwaita Darker")
--no-kitty-theme       Leave kitty following Omarchy's theme
--no-btop              Don't change btop's theme
--no-snapshot          Skip the btrfs snapshot
--no-desktop-folder    Leave the desktop showing your home folder
--dry-run              Show what would happen without changing anything
```

With the curl install, pass options after `bash -s --`:

```bash
curl -fsSL https://raw.githubusercontent.com/paulcfry67/omarchy-plasma/main/install.sh | bash -s -- --full --kitty-theme "Tokyo Night"
```

Run `kitten themes` to browse kitty theme names.

## Uninstall

```bash
./uninstall.sh                    # restore Omarchy's login, remove kitty/btop changes
./uninstall.sh --remove-packages  # also remove the Plasma packages (kitty is kept)
```

Or without cloning:

```bash
curl -fsSL https://raw.githubusercontent.com/paulcfry67/omarchy-plasma/main/uninstall.sh | bash
```

The kitty color theme is left in place. Delete the `BEGIN_KITTY_THEME` block in `~/.config/kitty/kitty.conf` if you want kitty to follow Omarchy's themes again. Or roll back the whole machine to the "before omarchy-plasma" snapshot.

## Notes

- **Don't start Plasma from a text console while Hyprland is running.** Both sessions share your user's systemd/D-Bus services, which Omarchy has already set up for Hyprland, so `plasmashell` crashes with "requesting unexisting screen". Always start Plasma from the login screen.
- **Kitty theme applies to both sessions.** It's added to the shared `kitty.conf`, so kitty keeps that theme even when you change themes in Omarchy. Use `--no-kitty-theme` if you'd rather keep Omarchy's theme in kitty.
- **GTK theming.** Plasma's appearance settings can overwrite shared GTK theme files. If Omarchy apps change color after you tweak Plasma, re-pick your theme from the Omarchy menu.
- The SDDM setup was tested on Omarchy 4.0.6 with Plasma 6.8 and kitty 0.49. The greetd setup was tested on Omarchy 4.6.3.

See [docs/manual-setup.md](docs/manual-setup.md) for the step-by-step manual version and the reasoning behind each change, and [CHANGELOG.md](CHANGELOG.md) for what changed in each version and the issues fixed along the way.

| Dev | Date | Desc |
|:-|:-|:-|
|pfry|2026-12-30|Support Omarchy's greetd login screen|
|pfry|2026-11-02|Fix some sizing issues for virtual machines|
|pfry|2026-11-01|Initial commit|
