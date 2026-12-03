# kdepad

Hide running windows off every virtual desktop on KDE Plasma 6, and call them
back when you want them.

A hidden window keeps running. It is gone from all desktops, the taskbar,
Alt+Tab, the pager and the Overview until you call it back.

## Screenshots

The picker, as a grid of thumbnails and as a list:

<p align="center">
  <img width="720" alt="The picker showing the hidden windows" src="https://github.com/user-attachments/assets/6a3885b9-fe00-46a8-af6a-0c74a610869f" />
</p>
<p align="center">
  <img width="720" alt="The picker showing the hidden windows, in its other view" src="https://github.com/user-attachments/assets/dbce5686-11f8-49d6-b9ee-e37e85c9d6f0" />
</p>

The tray menu:

<p align="center">
  <img width="380" alt="The tray menu: the hidden windows, then Bring everything back, Reload config, Edit config and Quit" src="https://github.com/user-attachments/assets/f27c5b64-5dd3-4ed7-83a2-702fd353acb0" />
</p>

## Install

kdepad is one file. It needs Plasma 6 and PyQt6, and offers to install PyQt6
if it is missing.

```sh
curl -LO https://github.com/mudlej/kdepad/releases/latest/download/kdepad
chmod +x kdepad
./kdepad
```

Put the file where you want to keep it before the first run. That run adds
kdepad to login autostart and the app launcher and puts `kdepad` on your PATH.
`kdepad uninstall` undoes all of that.

## Use

| Key            | What it does                                   |
| -------------- | ---------------------------------------------- |
| `Meta+H`       | Hide the focused window                        |
| `Meta+Shift+H` | List the hidden windows; type to filter, Enter |
| `Meta+Ctrl+H`  | Bring back the most recently hidden window     |

The tray icon does the same with the mouse. A window you bring back lands on
the desktop you are on.

Quitting kdepad brings every hidden window back, so nothing is out of reach
while it is not running. Start it again before you log out, as you do when
updating it, and it asks whether to hide the same windows again.

The list can also be a larger grid with a thumbnail of each hidden window.
`Ctrl+G`, or the button beside the search box, switches between the two, and
the config sets which one kdepad starts with. In the grid, the slider at the
bottom, `Ctrl+scroll`, `Ctrl++` and `Ctrl+-` change the thumbnail size
(`Ctrl+0` puts it back). Drag the picker by its edge to resize it. kdepad
remembers both sizes.

## Config

`~/.config/kdepad/config.toml`, applied with `kdepad reload`:

```toml
[shortcuts]
stash  = "Meta+H"
picker = "Meta+Shift+H"
last   = "Meta+Ctrl+H"

[picker]
view = "grid"           # thumbnails in a larger window; the default is "list"

[[app]]
name      = "Music"
match     = "spotify"   # window class, from `kdepad windows`
shortcut  = "Meta+S"    # hide when focused, otherwise bring it to you
autostash = true        # hide its window as soon as it opens
command   = "spotify"   # started by the shortcut when it is not running
```

## Commands

```
kdepad            run the tray daemon
kdepad windows    list open windows with their class and hidden state
kdepad pick       open the list of hidden windows
kdepad reload     re-read the config
kdepad restore    bring every hidden window back
kdepad quit       restore, then stop
kdepad uninstall  remove autostart, launcher entry, icon and PATH link
```

## Limits

Plasma 6 only; it drives KWin directly, so it does not work on other desktops
or on Plasma 5. Developed on Wayland.

Thumbnails in the grid need Plasma 6.8 or newer. Older versions refuse to take
them, and the grid shows app icons instead.

## License

GPL-3.0. See [LICENSE](LICENSE).
