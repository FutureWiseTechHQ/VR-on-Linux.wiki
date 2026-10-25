# WayVR on Debian 13 KDE with WiVRn (Wireless or USB-Cabled)

> **Scope:** Debian 13 (Trixie), KDE Plasma (Wayland preferred), WiVRn (including the Flatpak), Meta Quest 3, and an NVIDIA GPU. This guide also applies in principle to other compatible headsets and GPUs.
>
> **Updated:** 25 October 2026. WayVR changes over time: consult its official documentation if a button or setting has moved.
>
> **Important:** WiVRn must already be working before configuring WayVR. WayVR adds desktop screens, applications, keyboards, and movable/pinnable windows *inside VR*. It does not replace WiVRn, install an NVIDIA driver, or require the SteamVR compositor.

## Contents

- [1. Prerequisites](#1-prerequisites)
- [2. Download and install WayVR](#2-download-and-install-wayvr)
- [3. Start WayVR through WiVRn](#3-start-wayvr-through-wivrn)
- [4. First launch and screen-sharing permissions](#4-first-launch-and-screen-sharing-permissions)
- [5. Controller controls and positioning](#5-controller-controls-and-positioning)
- [6. Launch applications and pin a window](#6-launch-applications-and-pin-a-window)
- [7. Optional: tall, narrow browser or chat window with Cage](#7-optional-tall-narrow-browser-or-chat-window-with-cage)
- [8. Run games while keeping overlays available](#8-run-games-while-keeping-overlays-available)
- [9. Customisation](#9-customisation)
- [10. Troubleshooting](#10-troubleshooting)
- [11. References and related guides](#11-references-and-related-guides)

## 1. Prerequisites

You will need:

- A functioning Debian 13 KDE desktop with graphics acceleration.
- A working WiVRn server and the WiVRn client installed on your headset.
- A working WiVRn connection, either wirelessly or over USB.
- A functioning desktop screen-sharing system (PipeWire and the appropriate desktop portal); on KDE this normally uses `xdg-desktop-portal-kde`.
- A downloaded WayVR AppImage for `x86_64` PCs.

WiVRn Flatpak (install only if it is not already installed):

```bash
flatpak install flathub io.github.wivrn.wivrn
```

To launch the WiVRn dashboard:

```bash
flatpak run io.github.wivrn.wivrn
```

You can confirm your KDE session type with:

```bash
echo "$XDG_SESSION_TYPE"
```

`wayland` is recommended for this KDE guide. WayVR also supports X11, but portal and window-capture behaviour may differ.

If you cannot share your desktop in WayVR, check the installed components:

```bash
sudo apt update
sudo apt install pipewire wireplumber xdg-desktop-portal xdg-desktop-portal-kde
```

**Do not install Monado or SteamVR merely to make WayVR work with WiVRn.** WiVRn provides the OpenXR runtime in this configuration.

## 2. Download and install WayVR

WayVR was previously known as WlxOverlay-S. Modern releases combine the overlay and dashboard, so **do not follow old instructions to install WlxOverlay-S and the WayVR Dashboard as separate applications**.

Open the official releases page:

https://github.com/wayvr-org/wayvr/releases

Download the current Linux **x86_64 AppImage** (not the ARM/aarch64 version). Its filename/version may differ from older tutorials.

Create a convenient application folder:

```bash
mkdir -p ~/Applications
```

Move your downloaded WayVR AppImage there using Dolphin, or use the following if your Downloads folder contains just the desired WayVR AppImage:

```bash
mv ~/Downloads/WayVR*.AppImage ~/Applications/
chmod +x ~/Applications/WayVR*.AppImage
```

Check that it is executable:

```bash
ls -lh ~/Applications/WayVR*.AppImage
```

To run it manually for testing, first establish a WiVRn headset connection, then double-click the AppImage in Dolphin or run:

```bash
~/Applications/WayVR*.AppImage
```

The AppImage approach does not require building WayVR or adding a third-party Debian repository. **Do not run the AppImage with `sudo`.**

If double-clicking does not start it, run it in Konsole to view errors. AppImage launch errors may involve missing FUSE 2 support; on Debian 13, check whether `libfuse2t64` is available via `apt search libfuse2` before installing anything. Do not change your system's FUSE setup blindly.

## 3. Start WayVR through WiVRn

The simplest WiVRn setup is to make WayVR the application started with the VR session.

1. Launch the WiVRn desktop dashboard.
2. Open its **Application** selection (older WiVRn versions may put this under **Settings → Autostart application**).
3. Choose **WayVR** if it appears in the application list.
4. Otherwise choose **Custom** and browse to the WayVR AppImage inside `~/Applications/`.
5. Start the WiVRn server and connect from your Quest 3. For USB mode, use the dashboard's **Connect via USB** facility after confirming ADB sees the headset.
6. Launch the selected WayVR application, if it does not start automatically.

**Note:** Choosing WayVR as the initial WiVRn application does not prevent launching VR games later. The relevant games can still be launched using WiVRn/Steam while WayVR runs as an overlay.

The upstream WayVR documentation says that **additional Steam Flatpak overrides are not normally needed when using WiVRn or Monado**. This guide assumes native Debian Steam, as in the documented setup, and does not apply the SteamVR-specific Flatpak workaround.

## 4. First launch and screen-sharing permissions

When WayVR first requests access to your desktop, KDE may show a PipeWire/desktop-portal screen-sharing dialogue.

1. Put the headset on, but keep an eye on KDE notifications and the PC desktop.
2. Select/allow the screen WayVR asks to capture.
3. On multi-monitor setups, pay attention to the **order** in which the screens are requested and selected.
4. Repeat for additional displays.

If you selected screens in the wrong order, the pointer may move on the wrong monitor. In the WayVR Dashboard, open **Settings → Clear PipeWire tokens**, then choose **Restart software** and repeat the sharing permissions in the correct order.

If screen requests are confusing, run the AppImage from Konsole to see its instructions and check KDE's notifications.

The latest WayVR may begin in an OpenXR home/background environment. Headset passthrough can be enabled by default; use the WayVR dashboard/background settings to choose an alternative environment if desired.

## 5. Controller controls and positioning

Once WayVR is running, its **working set** is the current collection of windows, screens, keyboard, and other overlays.

Typical non-Vive controller controls, per upstream WayVR documentation:

- **Show/hide working set:** double-tap the designated **B or Y** button (the default is described as a double-tap on the left-controller binding; if the button differs on your Quest, check Dashboard → Settings → Controls).
- **Move an overlay:** grab it, then move with the joystick.
- **Resize an overlay:** grab + click + joystick.
- **Scroll:** joystick up/down while pointing at the window.
- **Edit mode:** use the watch face, keyboard taskbar menu, or an application's title-bar edit button.

The left-wrist **watch** provides frequently used controls. You can move it between hands in Edit mode.

WayVR pointer colours indicate actions: **blue = left click**, **orange = right click**, **purple = middle click**. Controller bindings and pointer activation may be changed in **WayVR Dashboard → Settings → Controls**.

## 6. Launch applications and pin a window

To make a desktop window available in VR:

1. Show the WayVR working set and keyboard.
2. Use the WayVR dashboard/application launcher to add an application, screen, or window overlay.
3. For an already-open desktop application, select the appropriate screen/window capture where available.
4. Enter **Edit mode** and grab the resulting overlay to move it into the desired position.
5. Resize it as needed.
6. Select the overlay's positioning/attachment controls to keep it in place or have it follow a hand (where supported).
7. Leave Edit mode and return to your game.

Possible placements include above your line of sight, beside your view, or attached to your left hand so that twisting your wrist reveals it.

**Important:** The exact menu names vary between versions. Older guides refer to a “Monado dashboard” application launcher; the modern WayVR interface is integrated and may label this differently. You do **not** need to install a separate Monado runtime to use these features through WiVRn.

## 7. Optional: tall, narrow browser or chat window with Cage

This section adapts the practical workaround from the earlier FutureWiseTechHQ WayVR guide. That guide found that Firefox in a Cage/compatibility environment was useful for a tall, narrow streaming-chat window. **It was tested on an older Linux Mint configuration, not guaranteed on every Debian 13 / current WayVR release.**

Install Cage:

```bash
sudo apt update
sudo apt install cage
```

Check it exists:

```bash
command -v cage
```

Cage is a minimal Wayland kiosk compositor. It can provide a separate compatibility environment for some applications that do not behave as desired in WayVR's native capture/launch modes.

In WayVR's application launcher, if your installed release exposes the corresponding options:

1. Select **Firefox**.
2. Select **Compatibility/Cage** mode (if available).
3. Pick a modest render resolution such as **720p**, or **480p** for a small chat window.
4. Choose a **Tall** layout/aspect option.
5. Launch Firefox.
6. Open your chat or other webpage; if you use Twitch, open its chat pop-out view.
7. Enter Edit mode, move and resize the window, and set its position or left-hand attachment.

If it will not launch, first test a simple application (such as Calculator) using the normal application launcher and then retry. This helped in the earlier guide but is **not a confirmed universal fix**. You can also test a normal widescreen browser overlay as a fallback.

Cage is optional; **you do not need it for ordinary WayVR screen overlays**, especially on a functioning KDE Wayland desktop.

## 8. Run games while keeping overlays available

After WiVRn and WayVR are both running:

1. Open Steam or your preferred VR game launcher.
2. Start a game configured to use WiVRn's OpenXR runtime, with xrizer/OpenComposite as appropriate for that game.
3. Show and hide the WayVR working set while in the game.
4. Position the desktop, browser, or chat overlay without quitting the game.

WayVR provides the overlay. Game compatibility still depends on your chosen OpenXR/OpenVR compatibility method. Launching SteamVR is **not** a prerequisite for this WiVRn-focused workflow.

## 9. Customisation

Use the **WayVR Dashboard → Settings** for most customisation. For advanced options, the upstream project documents user overrides under:

```text
~/.config/wayvr/conf.d/
```

Only create a manual configuration file if you actually need options unavailable in the dashboard. The upstream example is:

https://github.com/wayvr-org/wayvr/blob/main/wayvr/src/res/config.yaml

Read the comments before editing. A new release may add, rename, or remove configuration options.

For a no-passthrough home background, consult WayVR's OpenXR skybox/background documentation:

https://wayvr.org/docs/

## 10. Troubleshooting

### WayVR launches but no desktop screens appear

- Ensure KDE is running with a functioning PipeWire screen-sharing portal.
- Check the KDE screen-sharing consent dialogue and notifications on the PC.
- If display order is wrong, clear PipeWire tokens in WayVR settings and restart WayVR.
- If WayVR is running but your desktop is not captured, confirm `xdg-desktop-portal-kde` is installed and the desktop session is healthy.

### Nothing happens when running the AppImage

- Confirm the download is the **x86_64** build for your PC.
- Check execution permissions (`chmod +x ~/Applications/WayVR*.AppImage`).
- Launch from Konsole to see the actual error message.
- Check whether AppImage/FUSE dependencies are missing rather than assuming a VR runtime failure.

### WayVR is not offered in WiVRn's application list

- Choose **Custom** in WiVRn and browse to the AppImage under `~/Applications`.
- Make sure the file has execute permissions.
- WiVRn dashboard UI labels differ between versions.

### Mouse is on the wrong monitor or moves incorrectly

- First clear PipeWire tokens and reselect displays in the correct order.
- If the cursor is on the right screen but tracks strangely, enter Edit mode and try WayVR's **Mouse Fixes** choices for that screen.

### Can't create a narrow vertical chat window

- Try the optional Cage method described above.
- Try Firefox as the app, with a 480p/720p tall layout if offered.
- Be aware that this is adapted from an older tested configuration; newer WayVR builds may expose different controls.

### USB WiVRn will not connect and ADB shows no device

This is a headset/USB connectivity problem, not a WayVR overlay problem. Check:

```bash
lsusb -d 2833:5018
adb devices -l
```

In an actual Debian 13 + Quest 3 troubleshooting session, `lsusb` recognised the Quest while ADB repeatedly failed with `LIBUSB_ERROR_IO`. **Moving the Quest cable to a different physical motherboard USB port immediately restored ADB detection.** Therefore test a different direct USB port and data-capable cable *before* reinstalling drivers, modifying udev rules, or changing WiVRn.

### Logs

WayVR's upstream documentation identifies this usual log path:

```bash
cat /tmp/wayvr.log
```

If absent, launch WayVR from a terminal and check the terminal output and the documentation for the version installed.

## 11. References and related guides

- [FutureWiseTechHQ VR-on-Linux Wiki](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/)
- [FutureWiseTechHQ: How to Add and Pin a Window in-game using WayVR](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/How-to-Add-and-Pin-a-Window-in-game-using-WayVR)
- [FutureWiseTechHQ: Cabled WiVRn Setup and Usage](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/Cabled-WiVRn-Setup-and-Usage)
- [Official WayVR repository and releases](https://github.com/wayvr-org/wayvr)
- [Official WayVR installation instructions](https://wayvr.org/docs/basics/installation/)
- [Official WayVR configuration instructions](https://wayvr.org/docs/basics/configuration/)

---

*This new guide was prepared for the FutureWiseTechHQ VR-on-Linux Wiki using its existing tutorials and current upstream WayVR documentation. Older Linux Mint/Cage instructions are identified as a historical workaround rather than guaranteed Debian 13 behaviour.*

*Original FutureWiseTechHQ guide material: © 2026 FutureOnVR, CC BY-SA 4.0. Adaptations should preserve attribution and share-alike terms where applicable.*
