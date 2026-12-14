# Peers for Tailscale

An unofficial Tailscale client for the [CardputerZero](https://docs.m5stack.com/en/CardputerZero)
launcher. It runs in the launcher's built-in terminal.

![Device list](screenshots/list.png) ![QR login](screenshots/login.png)

- **Log in with your phone:** if the Cardputer is not logged in, press Enter and scan the QR code
  on its screen. You can also log out (`m`, then `o`).
- **Devices:** lists every device on your tailnet with its IP and how you reach it (direct,
  DERP relay, or when it was last seen). Press `/` to filter.
- **Per device:** SSH in the same terminal, copy the IP/DNS name (read it back with `cz-peers-clip`),
  `tailscale ping`, details, a shell with `$IP` set, use as exit node.
- **SSH keys:** `K` (or `m`, then `k`) makes an SSH key if there is none and shows the public key
  as a QR code to scan with a phone. `k` on a device logs in once with its password and adds the
  key to its `authorized_keys` (Linux and macOS; on Windows the admin or user key file, with the
  permissions sshd wants), then lists it in a Peers section of `~/.ssh/config`. If ssh is refused,
  the app explains why and offers the next step: add the key, show it, or forget a changed host
  key. New host keys are accepted without the yes/no question, since Tailscale has already
  checked the device. Devices that run Tailscale SSH (no key needed) have a blue `S`.
- **This Cardputer:** IPs, account, key expiry, connect/disconnect, exit node, LAN access.
- No Tailscale yet? Press Enter to install it with the official script.

## Keys

Under Gh0st OS the last row works like
[Gh0st OS](https://github.com/therezor/CardPuterZeroOS/blob/main/docs/design.md#the-action-bar)'s
action bar: the screen sits right over the number row, so each action is a word right above the key
that runs it, at any text size. In the stock launcher the letter keys below are the way.

| Key | Action |
|---|---|
| 4 | back |
| 5, 6, 7 | the actions written above them: SSH / Copy / Find in the list, SSH / Add key / Ping on a device, User / Port / Connect before ssh, On-Off / Exit node / Log out on This device, No / Yes in a question |
| 8 (≡) | the menu: every action, with its letter (in the list, on a device's details, on This device) |
| F / X, Enter | move, open the device's actions |
| Del | in an empty filter: back (Esc belongs to the terminal) |

While you type (the filter, or a field after 5 User or 6 Port) the digits type, and the last row
shows the keys instead; Enter ends it. Letters type the SSH user name straight away. The letter keys still work: `s` ssh, `k` add key, `K` show key, `y` copy, `p` ping,
`i` details, `m` this device, `l` log in, `/` filter, `?` help, `q` quit.

## Install

From the CardputerZero app store, or build the package on the device:

```sh
sudo bash install.sh        # builds build/cz-peers_<version>_all.deb and installs it
```

The package was called `cz-tailscale` up to 1.1.0; installing `cz-peers` replaces it and keeps the saved SSH users.

The package makes the desktop user Tailscale's operator (`tailscale set --operator`), so the app
can change settings without sudo.

## Gh0st OS

Peers also runs on [Gh0st OS](https://github.com/therezor/CardPuterZeroOS), in its terminal (gh0st-term):

- Esc opens the terminal's own menu there, so `4` (or `Z`) goes back, `q` quits Peers, and in the
  filter Del on an empty line goes back.
- In the terminal's Magnify mode (the default) Peers lays itself out in the part of the grid the
  screen shows, at the terminal's cell size.
- Gh0st OS runs every app in a sandbox, which hides `~/.ssh` and blocks sudo. SSH with a password
  works. To use SSH keys (`K`, `k`), turn off Isolation for Peers in Settings > Apps.
- Installing Tailscale, or letting the desktop user change its settings, needs root once. Peers puts
  `cz-peers-setup` on the clipboard: in Terminal press Esc, `p`, Enter, and type your password. The
  package also sets the operator by itself whenever Tailscale is installed after Peers.

## How the QR code is shown

The terminal's cells are 7x15 px, too coarse for a QR code. The login view fills the left part of
the terminal with white cells, and the app draws the code on top of them in `/dev/fb0`. The
launcher only repaints cells whose content changes, so the code stays on screen. The framebuffer
is opened for each repaint and closed again.

On Gh0st OS the app never opens the framebuffer: gh0st-term stops drawing while a program in it
holds the screen open. The code is sent as a Sixel image, which gh0st-term draws over the white
cells. `app/qr.py` is a small built-in QR encoder, so the package has no extra dependencies.

## Development

- `tools/fake_tailscaled.py` serves a fake LocalAPI with placeholder devices. Run the app with
  `CZ_TS_SOCKET=<socket>` to try logging in and out without touching the real tailscaled.
  `FAKE_LOOPBACK=1` adds a device at 127.0.0.1 (this machine's own sshd) to try the ssh error
  hints; `CZ_TS_SSH_DIR=<dir>` makes the app keep its key and ssh config there instead of `~/.ssh`.
- `tools/drive.py` runs the app in a 45x10 pty and types keys. `tools/show.py` prints the screens.
- `tools/screenshot.py` renders a recording the way the launcher's terminal draws it (its 16-colour
  palette, fonts and cell size). The store screenshots were made this way from the fake daemon.
- `tools/qr_check.py` decodes what `app/qr.py` encodes and checks it.

## License

MIT. Unofficial app, not affiliated with or endorsed by Tailscale Inc. Tailscale is a registered
trademark of Tailscale Inc.
