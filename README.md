# Deskflow for Omarchy

Use your Omarchy PC's keyboard and mouse on your other computers (Windows, macOS, Linux) with [Deskflow](https://github.com/deskflow/deskflow). The plugin runs Deskflow without its window and adds:

- **A bar widget** that switches Deskflow on and off and shows which computers are connected. It also switches between saved layouts and gives you the address and TLS fingerprint the other computers need.
- **Guided setup.** Name the computer, then work down a checklist. It covers installing Deskflow, the TLS certificate, the background service, opening the firewall port, NordVPN blocking the LAN, and pairing a new computer by comparing fingerprints. Fixes that need your password open in a terminal.
- **A layout window.** Drag your monitors and the other computers into place, then press Apply. The window writes the Hyprland monitor positions and the matching Deskflow links. A computer can sit against just part of an edge, for example beside one monitor only. Save a layout as a preset and switch back to it from the bar with keys 1–9.
- **Quiet notifications.** You get one notification when a computer connects or disconnects. If the same event repeats, that notification updates and counts up ("LAPTOP disconnected (3)") instead of stacking new ones.
- **Gaming mode.** One switch in the panel for playing games on the other computer, with any layout. See [Gaming mode](#gaming-mode).
- **Optional monitor input switching.** If a monitor is cabled to both computers, a preset can switch its input over DDC/CI and take it out of this computer's layout.

## Screenshots

These use example data: computer names, addresses and monitors are made up.

| Arrange monitors | A preset that hands a monitor to the other computer |
|---|---|
| ![Arrange monitors window with a MacBook left of three monitors](docs/layout.png) | ![The LG monitor shows the MacBook, which sits above the Dell](docs/layout-shared.png) |

| Setup | Bar panel (gaming mode on, pointer locked) |
|---|---|
| ![Setup checklist with every step done](docs/setup.png) | ![Bar panel: the bar icon is a lock and a notice says the pointer is locked to the MacBook, with a Release button; gaming mode is on](docs/panel.png) |

> **Omarchy is the server: the computer whose keyboard and mouse you use.** It can't be a client yet, so another computer can't control it. On Wayland, Deskflow's client moves the pointer through the desktop portal's RemoteDesktop interface. Hyprland's portal (`xdg-desktop-portal-hyprland`, 1.4.1 when this was written) doesn't provide that interface, so `deskflow-core client` stops with `No such interface "org.freedesktop.portal.RemoteDesktop"` and then crashes. Hyprland does provide the InputCapture interface, which the server needs, so server mode works. The plugin still offers the client role, but it won't start Deskflow as a client while that interface is missing, so it never crash-loops or fills your notifications. Setup shows the reason instead. When Hyprland adds RemoteDesktop support, client mode will work without changes. Progress: [Deskflow discussion #7499](https://github.com/deskflow/deskflow/discussions/7499).

## Install

```sh
omarchy plugin add https://github.com/TesserariusLLC/omarchy-deskflow.git --enable
```

Click the monitor icon in the bar, then **Set up Deskflow**.

Needs: `deskflow` (setup installs it), `jq`, `openssl`. Optional: `ddcutil` for input switching, `ufw` if you use it.

## Using it

| Where | What |
|---|---|
| Left click | Panel: on/off, layouts, address, fingerprint, start at login |
| Middle click | Switch Deskflow on or off |
| Panel keys | `S` on/off · `G` gaming mode · `A` start at login · `P` layouts · `1`–`9` apply a layout · `L` arrange monitors · `E` edit presets · `U` setup · `C` copy address · `O` Deskflow's own window |
| Terminal | `omarchy-shell deskflow layout` · `omarchy-shell deskflow setup` |

### Connecting a computer to this one (server)

1. Install Deskflow on the other computer and set it to client mode. Enter the IP shown in the panel. Deskflow adds port 24800 for you. If a computer has more than one network (VPN, virtual machines), use the address on the network both computers share.
2. In **Setup**, click **Pair**, then connect from the other computer.
3. When the fingerprint appears, check it against the one shown on the other computer, then trust it. You only do this once per computer. A computer you've paired before is already trusted and reconnects without asking. Setup lists it under "Connected now".
4. In **Arrange monitors**, add the computer under the exact name it uses and drag it next to the edge you'll cross to reach it.

### Using this computer as a client

Not possible on Hyprland yet; see the note at the top. On a desktop whose portal supports RemoteDesktop: in **Setup**, choose **Client** and enter the server's IP. Then click **Check** to fetch the server's fingerprint, and trust it if it matches what the server shows. The server's own layout decides where this computer sits.

## Layouts and presets

- Deskflow treats each computer as one rectangle: the outline around all of its monitors. Monitors from different computers can't alternate left to right. To get that arrangement, hand the middle monitor to the other computer with input switching.
- A computer's size only changes where along an edge the pointer crosses. If Deskflow logs a computer's size (Debug log level), the window offers it.
- A Hyprland config reload brings every monitor back to its configured position. The plugin then re-applies the active preset's positions, but not its input switching.
- **Shared monitors and the other computer's display settings.** When a preset hands a shared monitor back to this computer, the other computer often still counts that monitor as part of its desktop. It's switched away from, but its cable is still plugged in. Deskflow then sees the other computer as wider than its visible screens, and the pointer has to cross an invisible area before it comes back. Tell the other computer to stop using that monitor whenever you switch:
  - **Windows:** press Win+P. Pick **PC screen only** when the monitor comes back to this computer, and **Extend** when you hand it to the other computer.
  - **macOS:** in System Settings → Displays, mirror or disconnect it.
  - **Linux:** turn the output off in its display settings.

  You can put that reminder in the preset's note, so it shows each time you apply the preset.
- **Changing a preset.** The pencil on a preset, in the bar panel or the layout window, opens its name and note for editing, with a Delete button beside them. To change its layout, click the preset to load it, move things, then press **Update preset**. Typing a different name there saves a copy instead.
Presets are stored in `~/.config/omarchy-deskflow/presets.json`. The plugin points Deskflow at `~/.config/omarchy-deskflow/deskflow-server.conf`.

## Gaming mode

Turn on **Gaming mode** in the panel (or press `G`) when you play games on another computer using this computer's keyboard and mouse. It works with any layout and any client (Windows, macOS or Linux). For everyday work on the other computer, leave it off.

### Why games need it

Hyprland passes your input to Deskflow in a way that games don't handle well. Everyday typing doesn't notice, but games do:

- **Held keys arrive as rapid taps.** Hyprland repeats a held key by sending key-up and key-down at your key repeat rate, about 25–40 times a second. A game sees a held movement key being tapped over and over. Depending on the game, you get stuttering movement, dropped input, or an anti-spam disconnect. Call of Duty, for example, kicks you with "Client command overflow".
- **Keys get stuck, or the keyboard stops reaching the other computer.** When any keyboard's keymap changes on this desktop, Hyprland rebuilds the keyboard it hands to Deskflow. A key held at that moment never gets its release, so it stays down on the other computer until you press it again there. The input method fcitx5 changes its keymap whenever focus moves on this desktop. So a notification, a dialog, or an app taking focus here mid-game can trigger it.

- **One scroll-wheel notch turns into many.** Gaming mode can't fix this one. Over Deskflow, a single notch of the mouse wheel can reach the other computer as several wheel clicks. Hyprland reports each wheel step to Deskflow twice, with one value in the wrong unit, and Deskflow 1.27 adds the two together. Mice with high-resolution wheels, which split each notch into several smaller steps, make it much worse: many Logitech mice do, often around 8 steps per notch. If a game uses the wheel for something like switching weapons, one scroll can trigger it dozens of times. Call of Duty, for example, then disconnects you with "Client command overflow". Bind those actions to a key or mouse button instead. Buttons arrive correctly.

None of this happens with a keyboard and mouse plugged straight into the other computer.

### What it changes

While gaming mode is on and Deskflow is running, the plugin turns off key repeat on this desktop. If fcitx5 still changes its keymap as focus moves (the fcitx5 fix in Setup isn't applied), it also stops fcitx5 (Omarchy's `omarchy-fcitx5` unit). Switching gaming mode or Deskflow off puts both back; if putting something back fails, the plugin tries again the next time. The switch is remembered across restarts. The trade-offs while it's on:

- Held keys don't repeat on either computer, so holding Backspace or an arrow key acts once. That's why it's best left off outside games.
- Without the fcitx5 fix, fcitx5 features don't work, including Shift+CapsLock compose sequences and input methods for languages such as Chinese, Japanese or Korean. With the fix, fcitx5 keeps running.

Each of these changes rebuilds the keyboard, and Deskflow would keep using the old one. So the plugin restarts Deskflow when gaming mode switches on or off, and after any Hyprland config reload. The other computer reconnects for a moment each time.

### Keep the pointer on the game: Scroll Lock

Gaming mode doesn't stop the pointer leaving the game. A fast flick or a game recentring the mouse can push it over a screen edge. From then on your input goes to this desktop instead of the game. To prevent that, move onto the other computer and press **Scroll Lock** on this computer's keyboard. Deskflow keeps the mouse and keyboard there until you press it again. While the lock is on, the bar icon turns into a lock and the panel says which computer the pointer is locked to. This helps on keyboards with no Scroll Lock light. If you lock the pointer to another computer while gaming mode is off, a notification offers to turn it on. Many compact and laptop keyboards put Scroll Lock on an `Fn` layer. Use both: gaming mode fixes how keys arrive, and Scroll Lock keeps them going to the game.

### If something goes wrong

- **The pointer reaches the other computer but typing doesn't:** move the pointer back to this computer and out again; if that doesn't help, switch Deskflow off and on in the panel. If it keeps happening, open **Setup** and use **Fix** on "Stop fcitx5 cutting off the keyboard" (see below).
- **A key keeps acting as if held:** press and release it once, on either keyboard.
- **The pointer won't leave this computer:** Scroll Lock is probably still on; the bar icon shows a lock when it is. This happens when the other computer disconnects while the pointer is locked there: the pointer comes back here and stays locked. On Wayland, Deskflow only sees your keys while the pointer is on another computer, so pressing Scroll Lock here does nothing. The plugin notices this and releases the lock within a few seconds (it restarts Deskflow). If it's still stuck, click **Release** in the panel's lock notice, or switch Deskflow off and on.
- **The pointer is stuck on the other computer and nothing reaches it:** the other computer's Deskflow client has lost the connection. Restart Deskflow on the other computer, or switch Deskflow off and on in this panel. If your keyboard and mouse are both on the other side, plug something into this computer or use the other computer's own keyboard to restart its client.

### Typing stops reaching the other computer (fcitx5)

Omarchy runs the input method fcitx5, which by default changes its keymap every time focus moves on this desktop. Each keymap change makes Hyprland (0.57 and earlier) replace the keyboard it hands Deskflow, and the replacement only starts sending keys after the pointer next crosses a screen edge. The mouse keeps working, so it looks as if only the keyboard dropped.

Setup's **Fix** sets `PersistentVirtualKeyboard=True` in `~/.config/fcitx5/conf/waylandim.conf` and restarts fcitx5 and Deskflow once. fcitx5 then keeps one keyboard for the whole session and stops changing the keymap as focus moves. Input methods and Shift+CapsLock compose keep working. To undo it, delete that line and run `systemctl --user restart omarchy-fcitx5`.

## Files it touches

- `~/.config/Deskflow/Deskflow.conf`: role, computer name, server address, links file, certificate path, and `[computer_*]` sections (Deskflow 1.27 only recognises computer names listed there).
- `~/.config/Deskflow/tls/`: certificate, `trusted-clients`, `trusted-servers`.
- `~/.config/systemd/user/omarchy-deskflow.service`: runs `deskflow-core server|client`.
- `~/.config/omarchy-deskflow/` and `~/.local/state/omarchy-deskflow/`.
- `~/.config/fcitx5/conf/waylandim.conf`: only if you click **Fix** on the fcitx5 check in Setup. It adds `PersistentVirtualKeyboard=True` and leaves the rest of the file alone.

## Removing it

```sh
~/.config/omarchy/plugins/tesserarius.deskflow/bin/deskflowctl uninstall   # stops and removes the service
omarchy plugin remove tesserarius.deskflow
```

Your Deskflow settings and presets are kept.

## Development

```sh
node tests/layout.test.js        # layout geometry
bin/deskflowctl preset apply <id> --dry-run
```

`bin/deskflowctl` does all the system work. The QML only calls it. See its header for every command.
