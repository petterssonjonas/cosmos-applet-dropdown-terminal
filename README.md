# Cosmos Dropdown Terminal

A COSMIC panel applet with a persistent dropdown terminal. The included backend is adapted from [COSMIC Terminal](https://github.com/pop-os/cosmic-term). You do not need an external `cosmic-term` executable.

Click the panel icon to show or hide the terminal. Right-click the icon to open **Settings**.

The terminal starts at 40% of the screen height and 100% of its width. It stays above other windows by default. Click the terminal to type. Click another window to give that window keyboard input. The terminal stays visible.

Hiding keeps shells, jobs, tabs, panes and scrollback. Closing the window hides it. If you exit the last shell, the next show starts a new shell.

## Requirements

Runtime: a COSMIC Wayland session with layer-shell and data-control clipboard support, working graphics drivers and terminal fonts. There is no X11 fallback. No Python process or external clipboard command is needed at runtime.

The applet and backend target **COSMIC Epoch 1.12.0**, with libcosmic pinned to `be7937d5c2495d002311709d0e68c3f8f845265a`; keep both checked-in lockfiles when rebuilding. The backend needs the desktop session's `WAYLAND_DISPLAY` and deliberately reconnects there instead of using the panel's private `WAYLAND_SOCKET`. After upgrading, follow the backend restart procedure below once its shell jobs are finished; replacing executables alone does not update running processes.

Build/install: Rust **1.95 or newer** from [rustup](https://rustup.rs), `just`, Bash, GNU coreutils/findutils, Git and the native development packages below. The backend's file chooser uses COSMIC Files Epoch 1.12.0, locked to `f120c0cc6f994b577e88943f7cd98dd561561400`, which requires Rust 1.95. Distribution Rust packages can be too old. These are package examples, not a claim that all distributions were tested.

Fedora:

```sh
sudo dnf install git just gcc-c++ cmake pkgconf-pkg-config desktop-file-utils \
  expat-devel freetype-devel fontconfig-devel wayland-devel libxkbcommon-devel \
  libxkbcommon-x11-devel libinput-devel mesa-libEGL-devel libX11-devel \
  libXcursor-devel libXi-devel libXrandr-devel dbus-devel openssl-devel
```

Debian 13 or newer:

```sh
sudo apt update
sudo apt install git just build-essential cmake pkgconf desktop-file-utils \
  libexpat1-dev libfreetype-dev libfontconfig-dev libwayland-dev libxkbcommon-dev \
  libxkbcommon-x11-dev libinput-dev libegl1-mesa-dev libx11-dev libxcursor-dev \
  libxi-dev libxrandr-dev libdbus-1-dev libssl-dev
```

Arch Linux:

```sh
sudo pacman -S --needed git just base-devel cmake pkgconf desktop-file-utils \
  expat freetype2 fontconfig wayland libxkbcommon libxkbcommon-x11 libinput \
  mesa libglvnd libx11 libxcursor libxi libxrandr dbus openssl
```

Optional installation tests use Python 3 and `gio`: Fedora `sudo dnf install python3 glib2`; Debian `sudo apt install python3 libglib2.0-bin`; Arch `sudo pacman -S --needed python glib2`. These are not native terminal runtime dependencies.

## Build and install

Install rustup from its linked site first. Run these commands as your desktop user:

```sh
git clone https://github.com/petterssonjonas/cosmos-applet-dropdown-terminal
cd cosmos-applet-dropdown-terminal
rustup toolchain install stable
rustup override set stable
just build-release
just install
```

Use `sudo` only for system package prerequisites, never for `just build-release` or `just install`. Installation uses `~/.local/bin` and `~/.local/share`. It does not change panel entries or shortcuts. Use your mapped desktop user in a build container, not root.

### Install a prebuilt archive

Extract the archive and open its directory. Run `just install` as your desktop user. Do not run `just build-release` unless you want to rebuild. The archive includes the release executables in `target/release`.

You need `just`, Bash, GNU coreutils and `desktop-file-utils` to install. Rust and development packages are not needed for a prebuilt install. The laptop must use the archive's CPU architecture and compatible system libraries. These executables are not statically linked. If a required library or GLIBC version is unavailable, build from source on the laptop.

## Enable and use

In **COSMIC Settings → Desktop → Panel → Applets**, add **Cosmos Dropdown Terminal**. Reopen Settings or log in again if necessary. Close Settings, then explicitly enable **Super+§**:

```sh
just configure-shortcut
```

`just install` does not register a keyboard shortcut. Run `just configure-shortcut` in your desktop session, as your normal user, with COSMIC Settings closed. This uses **Super+§** when no shortcut is assigned. It keeps an existing shortcut for this terminal. COSMIC watches shortcut changes; a session restart is normally not needed. Reopen COSMIC Settings to refresh its list.

To set the shortcut manually, open **Settings → Input devices → Keyboard → Keyboard shortcuts → View and customize shortcuts → Custom → Add shortcut**. Use **Cosmos Dropdown Terminal** as the name. Use this command, with your actual home directory:

```text
'/home/YOUR_USER/.local/bin/cosmos-applet-dropdown-terminal-backend' toggle
```

Keep the single quotes around the absolute executable path. The applet identifies its shortcut by this exact command. Do not use `~` or change the quoting. Focus **Type key combination**, press Super and the desired key, then release.

Search for the action name in Keyboard shortcuts. COSMIC can display the binding as **Super+section**. Settings' global search does not list every custom binding. The `section` symbol is `§`; the printed keycap can differ from the symbol produced by your keyboard layout. Recording the combination in Settings uses your actual layout.

Only one action can use a shortcut. Registration keeps other actions, saves a `custom.before-dropdown` backup and refuses conflicts. `§` means the XKB `section` symbol, not a fixed physical key.

### Dropdown settings

Right-click the panel icon. Select **Settings**.

| Setting | Default | Use |
| --- | --- | --- |
| Monitor | Automatic | Choose a connected Wayland display from the dropdown. Display names include their connector, such as `DP-1`. |
| Height | 40% | Set the height as a percentage of the screen. |
| Width | 100% | Set the width as a percentage of the screen. A narrow dropdown is centered. |
| Always on top | On | Keep the dropdown above other windows without blocking their keyboard input. |
| Close on focus loss | Off | Hide the dropdown when focus leaves it. Keep its shells and jobs running. |

Height and width accept 1% to 100%. Select **Save** to apply edited settings to the open terminal. Select **Cancel**, press Escape outside a text field or close the popup to discard unsaved edits. Inside a text field, Escape leaves the field without closing settings. If Save reports an error, read the message: some fields may already be saved.

Use **Settings** to change the height and width. Mouse resizing is not supported. There is no resize handle or bottom size bar. The terminal has a minimum size of 96 × 96 logical pixels. The screen and reserved panel space limit its size.

For a multi-monitor setup, choose the desired display in **Monitor**. The list is read from the desktop Wayland connection and updates while settings is open when monitors connect or disconnect, even if the panel only appears on one monitor. **Automatic** keeps the current usable output, initially the first one advertised by the compositor; Wayland does not expose a universal primary-monitor flag. Saving moves the dropdown without closing its shells or jobs. If the selected monitor disconnects, its selection remains marked **disconnected**, the terminal falls back to another usable output, and it returns when that monitor reconnects. Existing saved connector names remain supported.

To change the shortcut, select its modifiers: **Super**, **Ctrl**, **Alt** or **Shift**. Enter a character or XKB key name, such as `§`, `F12`, `Escape` or `grave`. XKB names are case-insensitive; `Esc` and `escape` both become `Escape`. For **Super+Escape**, select **Super**, type `Esc` in the key field, then select **Save**. Pressing Escape in the field releases its focus rather than recording the key or closing settings. Do not press the whole combination in the key field. Close COSMIC Settings before you save a shortcut. If the combination is already in use, the applet shows an error and keeps the old shortcut. You can also record a combination in COSMIC Settings, as described above.

To reuse a built-in combination such as **Super+Escape**, remove its existing action in COSMIC Settings, then close COSMIC Settings before saving the applet shortcut. The applet respects COSMIC's disabled-default overrides; it does not treat a removed built-in as an active conflict. Active actions still prevent reassignment. Changing away from a reassigned built-in combination keeps that built-in disabled rather than unexpectedly restoring it.

The terminal opens at the top edge, above application windows and below reserved panel space. **Always on top** controls stacking only. With it off, clicking another application lets that application cover the dropdown. With it on, the dropdown stays above that application, but the application can receive keyboard input.

**Close on focus loss** controls visibility separately. With it on, moving focus to another application hides the dropdown. With it off, the dropdown stays open, even if another application covers it.

The applet icon and menu are exempt from focus-loss handling. Protection stays active while the pointer is over the icon or an applet menu is open. Leaving these controls restores the normal focus-loss policy. The icon becomes active after the backend confirms this protection. A full left-click toggles once, on release.

The shortcut and icon both hide an open dropdown or show a hidden dropdown. An open dropdown that another window covers is still open: the first toggle hides it, and the next toggle shows it above other windows. These actions do not close shells or jobs.

You can type when the dropdown appears. You do not need to click inside it first.

The terminal's close button hides the dropdown. It does not stop the backend or close its shells. Click the panel icon or use the shortcut to show the same session again. Use **Restart** in the panel menu only when you want to close all sessions.

Running `exit`, or pressing Ctrl+D in a shell that accepts it, closes that shell. If it was the last shell, the dropdown hides. The backend stays running. The next activation starts a new shell.

### Restart

Right-click the panel icon. The menu has **Settings** and **Restart**.

**Restart** stops the terminal backend, then opens a new terminal with the installed version.

**Warning:** Restart closes all terminal shells and running jobs. Finish your work first. Restart asks for confirmation. Select **Cancel** to keep the terminal running. To keep your shells and jobs, hide the dropdown instead.

### Copy and paste

Select terminal text. Use **Copy** in the right-click menu or press **Ctrl+Shift+C**. Paste into another application with that application's paste command. The backend keeps copied text available when you hide the dropdown or change **Always on top**. Another application can replace the clipboard contents normally.

Use **Ctrl+Shift+V** to paste into the terminal. If copying fails, a **Copy failed** message appears below the terminal content. The backend log contains the error.

### Backend controls

```sh
~/.local/bin/cosmos-applet-dropdown-terminal-backend toggle
~/.local/bin/cosmos-applet-dropdown-terminal-backend status
~/.local/bin/cosmos-applet-dropdown-terminal-backend reload
# WARNING: quit terminates shells and running jobs.
~/.local/bin/cosmos-applet-dropdown-terminal-backend quit
```

Removing the applet or installing an upgrade does not stop the backend. Finish its jobs, then select **Restart** from the panel icon menu. Remove and add the panel applet again to load the new click behavior and menu. Both the applet and backend must use the new version. If the installed applet has no Restart action, run `~/.local/bin/cosmos-applet-dropdown-terminal-backend quit` before adding it again. Restart and the `quit` command close all terminal shells. Logout also ends sessions. Do not restart the backend just to change settings: **Save** reloads preferences without closing shells.

If an old backend cannot protect panel interaction, the icon shows a warning and left-click toggling stays disabled. The right-click menu remains available for Restart. If a very old terminal blocks that menu, hide it with the shortcut first. After finishing its jobs, you can also use the `quit` command above. Interacting with the applet can start a stopped backend in the background; it does not show the dropdown until you activate it.

Preferences use `~/.config/cosmic/dev.jp.CosmosDropdownTerminal`, separate from stock COSMIC Terminal. Logs use `$XDG_RUNTIME_DIR/cosmos-applet-dropdown-terminal-backend/backend.log`; the control directory and socket are private to your user.

The backend uses the configured Wayland output, or an automatic fallback when it is unavailable, not the pointer's output. Autohiding panels can overlap it. A compositor disconnect stops the backend and closes its terminal sessions. There is no animation or session restoration after logout or a compositor restart.

Checks in an isolated COSMIC session covered all four combinations of Always on top and Close on focus loss. Other applications received keyboard input in every combination. Separate mouse-down and release checks confirmed one toggle per completed icon click. Moving the pointer away without changing focus did not hide the terminal. The backend process, shell process, shell variables and terminal dimensions stayed unchanged across normal toggles and focus-loss hiding.

Live checks also covered Save, Cancel, the applet-menu exemption, Super+F12, Restart, recovery after a stopped backend and release of an abandoned panel connection. Upgrade checks used a running older backend that rejected `panel-guard`; the new applet menu replaced it through Restart, after hiding the old terminal. `exit` and Ctrl+D closed the last shell and hid the dropdown; the next icon click started a new shell. Strict Clippy checks, all 82 tests and the release build passed. These checks do not cover every GPU or suspend path.

## Migration and removal

For an old `cosmic-dropdown-terminal` installation, remove its panel entry and shortcut. Finish its jobs, then run `cosmic-dropdown-terminal quit`. Before starting the new backend, run `just migrate`. This copies old preferences to the new namespace, retains the source and refuses existing destinations or unsafe files. Running sessions cannot be migrated. Replace the panel entry and explicitly configure the new shortcut. There are no legacy aliases. Remove old executable and desktop registrations with the old version's uninstaller, if available.

To remove this version, remove its panel entry and shortcut, finish jobs, quit the backend, then run `just uninstall`. Saved preferences remain.

## License

Independent project; not an official System76 application. GPL-3.0-only; see `LICENSE` and `terminal/LICENSE`. Upstream COSMIC Terminal source, translations, color schemes and notices remain under `terminal/`. Native dependency guidance: [libcosmic](https://github.com/pop-os/libcosmic#dependencies).
