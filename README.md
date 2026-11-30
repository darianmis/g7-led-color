# G7 Pro LED Color (WebUSB)

Change the **Xbox ring / dock color** on a **GameSir G7 Pro** right from Chrome — no app, no install. The color is written to the controller and **stored on it**, so it stays when you plug into an Xbox.

**Live page:** https://darianmis.github.io/g7-led-color/

## How to use

1. Open the live page in **Chrome on a computer or Chromebook** (see *What works* below).
2. Plug the **G7 Pro into USB-C** (wired) and power it on.
3. Click **Connect controller** and pick the GameSir device from the list.
4. Tap a preset or pick a custom color + brightness, then **Apply**.
5. Unplug and use the pad on your **Xbox** — the ring shows the color you set.

If the pad only shows up as `3537:1022` (native GIP mode), hold **Menu + Share** together until it re-enumerates, then reconnect.

## What works

WebUSB needs Chrome on a real computer:

- ✅ Chrome / Edge on **Windows, Mac, Linux, ChromeOS** (Chromebook)
- ❌ **iPhone / iPad** — iOS blocks USB for all apps and browsers
- ❌ **Xbox browser** — no WebUSB, and the console owns the controller
- ⚠️ **Managed/school Chromebooks** may have WebUSB disabled by admin policy

## How it works

Pure client-side HTML — the whole protocol runs in `index.html`. It speaks the G7 Pro's USB vendor config channel (VID `0x3537`): fills the five RGB lighting slots and the dock color (`0x1F3`) the same way the official app does, then stores it. No firmware flashing, no server, nothing leaves your machine.

Ported from the local Python/libusb tool `g7-led-probe`.

## Note

For your own controller / authorized use. The color write may be overridden by an Xbox system update or a GameSir Nexus sync — just re-apply.
