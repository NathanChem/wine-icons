# wine-icons

Gives Wine and Proton windows their program's own icon in a Hyprland dock.

Docks such as [nwg-dock-hyprland](https://github.com/nwg-piotr/nwg-dock-hyprland) find a window's
icon through a `.desktop` file named after the window's class. Wine windows (class `setup.exe`,
`game.exe`) and Proton games (class `steam_app_<id>`) have none, so the dock shows a "missing
icon" picture.

`wine-icons` listens to Hyprland's event socket. When such a window opens, it:

1. finds the program's `.exe` through the window's process (`/proc/<pid>/maps`),
2. reads the icon out of the executable's PE resources (`RT_GROUP_ICON` / `RT_ICON`),
3. saves it as a PNG under `~/.local/share/icons/wine-icons/`,
4. writes a hidden `.desktop` file (`NoDisplay=true`) for that window class.

For a Proton game (`steam_app_<id>`), the icon Steam installed for that game is used when there
is one, and the executable's own icon otherwise.

A `.desktop` file you made yourself is never touched: only files carrying the `X-Wine-Icons=1`
marker are rewritten.

## Requirements

- Hyprland (uses `hyprctl` and the `.socket2.sock` event socket)
- Python 3
- Pillow (`python-pillow`)

## Use

```sh
install -Dm755 wine-icons ~/.local/bin/wine-icons

wine-icons --once     # handle the windows that are open now, then exit
wine-icons            # stay running and handle each window as it opens
```

To start it with the session, add it to Hyprland's autostart, for example in `hyprland.conf`:

```
exec-once = ~/.local/bin/wine-icons
```

Log: `~/.cache/wine-icons.log`

## How the icon is read

The PE parser is in the script itself and has no dependency beyond the standard library: it walks
the resource directory, takes the first icon group, and rebuilds an `.ico` from the group entry
and its `RT_ICON` images. Pillow is used only to convert the largest image to PNG.
