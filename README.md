# claude-desktop-buddy

Claude for macOS and Windows can connect Claude Cowork and Claude Code to
maker devices over BLE, so developers and makers can build hardware that
displays permission prompts, recent messages, and other interactions. We've
been impressed by the creativity of the maker community around Claude -
providing a lightweight, opt-in API is our way of making it easier to build
fun little hardware devices that integrate with Claude.

> **Building your own device?** You don't need any of the code here. See
> **[REFERENCE.md](REFERENCE.md)** for the wire protocol: Nordic UART
> Service UUIDs, JSON schemas, and the folder push transport.

As an example, we built a desk pet on ESP32 that lives off permission
approvals and interaction with Claude. It sleeps when nothing's happening,
wakes when sessions start, gets visibly impatient when an approval prompt is
waiting, and lets you approve or deny right from the device.

<p align="center">
  <img src="docs/device.jpg" alt="The original M5StickC Plus build of the buddy firmware" width="500">
  <br><sub>Photo of the original M5StickC Plus build. The current firmware targets the M5Stack StopWatch — see <strong>Hardware</strong> below.</sub>
</p>

## Hardware

The firmware targets the **M5Stack StopWatch** (ESP32-S3, 1.75" 466×466 round
AMOLED touchscreen) with the Arduino framework and the **M5Unified** library.
M5Unified brings up the display, CST820 touch, BMI270 IMU, RX8130CE RTC,
ES8311 speaker, vibration motor, and power management automatically, so no
board-specific driver work is needed. (The original M5StickC Plus build lives
in the git history.)

## Flashing

Install
[PlatformIO Core](https://docs.platformio.org/en/latest/core/installation/),
then:

```bash
pio run -t upload
```

If you're starting from a previously-flashed device, wipe it first:

```bash
pio run -t erase && pio run -t upload
```

Once running, you can also wipe everything from the device itself: **touch
and hold → settings → reset → factory reset → tap twice**.

## Pairing

To pair your device with Claude, first enable developer mode (**Help →
Troubleshooting → Enable Developer Mode**). Then, open the Hardware Buddy
window in **Developer → Open Hardware Buddy…**, click **Connect**, and pick
your device from the list. macOS will prompt for Bluetooth permission on
first connect; grant it.

<p align="center">
  <img src="docs/menu.png" alt="Developer → Open Hardware Buddy… menu item" width="420">
  <img src="docs/hardware-buddy-window.png" alt="Hardware Buddy window with Connect button and folder drop target" width="420">
</p>

Once paired, the bridge auto-reconnects whenever both sides are awake.

If discovery isn't finding the device:

- Make sure it's awake (tap the screen or press any button)
- Check the device's settings menu → bluetooth is on

## Controls

The touchscreen is the primary input; the two buttons mirror it.

|                       | Normal / Watch       | Pet         | Info        | Approval                          |
| --------------------- | -------------------- | ----------- | ----------- | --------------------------------- |
| **Tap**               | next screen          | next page   | next page   | top half = approve, bottom = deny |
| **Tap a menu row**    | select that row      | —           | —           | —                                 |
| **Touch & hold**      | menu                 | menu        | menu        | —                                 |
| **Button A**          | next screen          | next screen | next screen | **approve**                       |
| **Button B**          | scroll / page        | next page   | next page   | **deny**                          |
| **Power** (short)     | toggle screen off    |             |             |                                   |
| **Power** (hold)      | power off            |             |             |                                   |
| **Shake**             | dizzy                |             |             | —                                 |
| **Face-down**         | nap (energy refills) |             |             |                                   |

The screen auto-powers-off after 30s of no interaction (kept on while an
approval prompt is up, or while showing the watch face on external power).
Any touch or button press wakes it.

## ASCII pets

Eighteen pets, each with seven animations (sleep, idle, busy, attention,
celebrate, dizzy, heart). Menu → "next pet" cycles them with a counter.
Choice persists to NVS.

## GIF pets

If you want a custom GIF character instead of an ASCII buddy, drag a
character pack folder onto the drop target in the Hardware Buddy window. The
app streams it over BLE and the device switches to GIF mode live. **Settings
→ delete char** reverts to ASCII mode.

A character pack is a folder with `manifest.json` and 300px-wide GIFs:

```json
{
  "name": "bufo",
  "colors": {
    "body": "#6B8E23",
    "bg": "#000000",
    "text": "#FFFFFF",
    "textDim": "#808080",
    "ink": "#000000"
  },
  "states": {
    "sleep": "sleep.gif",
    "idle": ["idle_0.gif", "idle_1.gif", "idle_2.gif"],
    "busy": "busy.gif",
    "attention": "attention.gif",
    "celebrate": "celebrate.gif",
    "dizzy": "dizzy.gif",
    "heart": "heart.gif"
  }
}
```

State values can be a single filename or an array. Arrays rotate: each
loop-end advances to the next GIF, useful for an idle activity carousel so
the home screen doesn't loop one clip forever.

GIFs are 300px wide and center on the 466×466 round screen. Crop tight to the
character — transparent margins waste screen and shrink the sprite.
`tools/prep_character.py` handles the resize: feed it source GIFs at any sizes
and it produces a 300px-wide set where the character is the same scale in
every state.

The whole folder must fit under 1.8MB — that's the desktop-side transport
limit documented in [REFERENCE.md](REFERENCE.md). (The 16MB flash has plenty
of headroom if that limit is ever raised.) `gifsicle --lossy=80 -O3 --colors 64`
typically cuts 40–60%.

See `characters/bufo/` for a working example.

If you're iterating on a character and would rather skip the BLE round-trip,
`tools/flash_character.py characters/bufo` stages it into `data/` and runs
`pio run -t uploadfs` directly over USB.

## The seven states

| State       | Trigger                     | Feel                        |
| ----------- | --------------------------- | --------------------------- |
| `sleep`     | bridge not connected        | eyes closed, slow breathing |
| `idle`      | connected, nothing urgent   | blinking, looking around    |
| `busy`      | sessions actively running   | sweating, working           |
| `attention` | approval pending            | alert, **buzzes**           |
| `celebrate` | level up (every 50K tokens) | confetti, bouncing          |
| `dizzy`     | you shook the device         | spiral eyes, wobbling       |
| `heart`     | approved in under 5s        | floating hearts             |

## Project layout

```
src/
  main.cpp       — loop, state machine, UI screens
  buddy.cpp      — ASCII species dispatch + render helpers
  buddies/       — one file per species, seven anim functions each
  ble_bridge.cpp — Nordic UART service, line-buffered TX/RX
  character.cpp  — GIF decode + render
  data.h         — wire protocol, JSON parse
  xfer.h         — folder push receiver
  stats.h        — NVS-backed stats, settings, owner, species choice
characters/      — example GIF character packs
tools/           — generators and converters
```

## Availability

The BLE API is only available when the desktop apps are in developer mode
(**Help → Troubleshooting → Enable Developer Mode**). It's intended for
makers and developers and isn't an officially supported product feature.
