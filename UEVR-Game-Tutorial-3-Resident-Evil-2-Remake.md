### UEVR Game Tutorial 3 - Resident Evil 2 (Remake)

> Note: I tried RE2 the standard UEVR way, just as done with GTA San Andreas DE above, but UEVR failed to detect a UEVR instance. That path was abandoned in favour of Praydog’s REFramework mod.

I also tried the ray-tracing standard version, but while the game did load into 3D VR, the REFramework menu would not open and Leon appeared transparent like a ghost.

So these are the working instructions.

## 1. Install Resident Evil 2 Remake on Steam

Then, right-click it in Steam Library and choose:

`Properties → Game Versions & Betas → dx11_non-rt`

Steam will automatically update the game, almost like a full re-download.

## 2. Run the game once in flatscreen

Get to a playable part of the game, then quit.

## 3. Install REFramework VR nightly

Download the latest nightly release from:

<https://github.com/praydog/REFramework-nightly/releases>

For me it was **REF Nightly 01320**.

Download the file `RE2_TDB66.zip` — the non-ray-tracing version — to `~/Downloads`.

Then run:

```bash
cd ~/Downloads
unzip -o RE2_TDB66.zip -d "(path-to-steam’s-RE2-install-folder)"
```

You can get this path by right-clicking RE2 in Steam Library and choosing:

`Manage → Browse Local Files`

For me the command was:

```bash
unzip -o RE2_TDB66.zip -d /mnt/1TBnvme/SteamLibrary/steamapps/common/RESIDENT\ EVIL\ 2\ \ BIOHAZARD\ RE2/
```

Each `\` represents a space.

## 4. Set the required Steam launch option

REFramework’s Proton/Linux instructions say to add this exact launch option in Steam:

```bash
WINEDLLOVERRIDES="dinput8.dll=n,b" %command%
```

**But if using WiVRn**, it needs to be **in addition to** the default WiVRn specifying command. 

So the full launch option string of text for WiVRn is:

```bash
PRESSURE_VESSEL_IMPORT_OPENXR_1_RUNTIMES=1 PRESSURE_VESSEL_FILESYSTEMS_RW=/var/lib/flatpak/app/io.github.wivrn.wivrn WINEDLLOVERRIDES="dinput8.dll=n,b" %command%
```

Add it in:

`Steam Library → RE2 → Right-click → Properties → General`

## 5a. The ALVR way of running the game

Use [Reference 1.1 – Connect Quest 3 to SteamVR over cable using ALVR](Reference-1.1-Connect-Quest-3-to-SteamVR-over-Cable-Using-ALVR).

If the mod loads correctly, you’ll see RE2 open in 3D behind the SteamVR interface. Switch to it using the bottom bar of the SteamVR interface.

> Note: The RE2 in-game pause menu is the same button as the SteamVR button on your left Quest 3 controller. Tap it, choose **Return to Game**, and you’ll be in the RE2 in-game pause menu.

You should now be able to open the REFramework menu by pointing at your left hand palm with your head and your right controller.

If that doesn’t work, hit the **Insert** key on your physical keyboard.

For me, neither worked at first, but using the non-ray-tracing version of Praydog’s RE2 mod plus the `dx11_non-rt` Steam version meant controller support worked, although the button layout differed from the prompts on screen.

I prefer to play with a gamepad, and Leon also no longer appeared as a transparent ghost.

### Best ALVR graphics while maintaining stability

I set SteamVR resolution to **250%** and chose **DX11** in the in-game main menu.

Play around with the in-game graphics settings and, optionally, different SteamVR resolutions.

## 5b. The WiVRn way of running the game

Use:
- [Reference 2.1: Wireless WiVRn Connection Steps, Every Time](Part-2-WiVRn-Setup-and-Usage#reference-21-wireless-wivrn-connection-steps-every-time), or:
- [Reference 2.2: Best Graphics settings for WiVRn Gaming](Part-2B-Cabled-WiVRn-Setup-and-Usage#reference-22-best-graphics-settings-for-wivrn-gaming)

...to get connected.

> Note: The RE2 in-game pause menu is the left controller's indented Menu Button. Press it, choose **Return to Game**, and you’ll be in the RE2 in-game pause menu.

You should now be able to open the REFramework menu by pointing at your left hand palm with your head and your right controller.

If that doesn’t work, hit the **Insert** key on your physical keyboard.

For me, neither worked at first, but using the non-ray-tracing version of Praydog’s RE2 mod plus the `dx11_non-rt` Steam version meant controller support worked, although the button layout differed from the prompts on screen.

> As noted in "5a" above, I prefer to play with a gamepad, because while the motion controllers work, not every possible action is mapped to the controllers, whereas they all are for a gamepad.


## 6. ALVR-ONLY: Fix REFramework not showing up in-headset

> Skip this step if using the WiVRn method.

Use the usual startup loop to get SteamVR running on your Quest 3.

Launch RE2.

Once running:

1. Press the SteamVR button on your left Quest 3 controller.
2. Select **Controller Bindings**.
3. Choose **Custom**.
4. Choose another binding.
5. Pick **Oculus Touch**, even if it was already on that.
6. I then selected **Show Binding on Controllers**.

Only then was I able to see the REFramework menu by pointing my right controller at my left palm.

Now you can close the bindings overlay, load into a game, and open this menu at any time to adjust settings.

---
## *Navigation*

Next Page: [Conclusion](Conclusion)

[← Back to Contents page](VR-on-Linux-Mint-v1.1)