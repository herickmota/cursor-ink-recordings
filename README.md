# Cursor Ink for Recordings

A GNOME Shell extension that shows a ring around your pointer and a ripple on
every click **only while you are recording your screen**, so people watching
your recordings can see what you clicked. The rest of the time, your desktop
looks normal.

It's built for bug reports, tutorials and demos: start a recording, and the
click effects turn on by themselves. Stop it, and they disappear.

## Credits

This project is based on **[Cursor Ink](https://github.com/michaelknap/cursor-ink)
by Michael Knap**, which draws the pointer ring and click ripples. All of the
drawing and click detection come from Cursor Ink. This project adds the
recording-only mode and its settings. If you want the effects shown all the
time, use the original
[Cursor Ink on GNOME Extensions](https://extensions.gnome.org/extension/11461/cursor-ink/).

Both projects are released under the MIT License; see [LICENSE](LICENSE).

## What counts as recording

| What you use | Effects shown? |
|---|---|
| GNOME's built-in recorder (Ctrl+Shift+Alt+R, or the screenshot tool's video mode) | Yes |
| Recorders that use screen sharing, such as Kooha and OBS | Yes, while **Include screen sharing** is on (default) |
| Sharing your screen in a video call | Yes, while **Include screen sharing** is on |

Turn off **Include screen sharing** if you don't want the effects during video
calls. GNOME's built-in recorder keeps working either way.

Turn off **Only while recording** to show the effects all the time, like the
original Cursor Ink.

## Settings

Open the extension's settings from the Extensions app or Extension Manager:

- **Only while recording** — show the effects only during a recording (default: on)
- **Include screen sharing** — also count screen sharing, needed for Kooha and OBS (default: on)
- **Show cursor ring** — a ring that follows the pointer
- **Diameter**, **Stroke width**, **Highlight colour** — how the ring and ripples look
- **Animate clicks** and **Ripple duration** — the ripple shown on left, middle and right clicks

## Compatibility

GNOME Shell 48–51 on Wayland or X11. Developed and tested on Ubuntu 26.04
(GNOME Shell 50).

## Installation

```bash
git clone https://github.com/YOUR_GITHUB_USERNAME/cursor-ink-recordings.git
cd cursor-ink-recordings
./install.sh
```

Run the script as your normal user, without `sudo`. It needs the GLib tools
(`glib-compile-schemas`).

Then log out and back in, and enable it:

```bash
gnome-extensions enable cursor-ink-recordings@herick-mota
```

If you also have the original Cursor Ink installed, turn it off, or you'll see
two rings.

## Development

Run the tests (Node.js 20 or later):

```bash
node --test tests/lifecycle.mjs
```

Build a zip for extensions.gnome.org:

```bash
./dist.sh
```

## How it works

Cursor Ink checks the pointer's button state about 60 times a second, without
grabbing input or reading input devices, and draws a ripple when a button goes
down. This extension starts and stops that check, and shows or hides the ring,
based on two signals GNOME Shell already provides:

- the screenshot tool's `screencast-in-progress` property, for GNOME's own
  recorder;
- the remote access controller's `new-handle` and `stopped` signals, for every
  screen capture session. GNOME marks each one as a recording or a screen share.

When nothing is recording, the check doesn't run at all.

## License

MIT. See [LICENSE](LICENSE).
