# WiVRn for wireless Quest 3 PCVR Gaming

> Introductory information: WiVRn is its own Linux VR streaming stack (instead of ALVR). The desktop side is the WiVRn Flatpak, the headset side is the WiVRn Quest app, and for Steam games you use the launch options shown by the WiVRn dashboard when needed. The Flatpak build already includes xrizer/OpenComposite support for OpenVR compatibility, and WiVRn supports Quest 3 plus Nvidia hardware acceleration including NVENC and Vulkan video encoding.

> The only viable option on Linux Mint is the WiVRn Flatpak, because there seem to only be distro-native options for Arch Linux, Fedora, Gentoo, and NixOS. For all other distros, such as ours, the Flatpak is recommended.

## WiVRn does NOT use SteamVR

WiVRn is an OpenXR streaming runtime, meaning one is not using SteamVR as the runtime.

This means that **SteamVR settings generally do NOT affect gaming via WiVRn**.

Changing these in SteamVR will usually not affect wiVRn gameplay:

- SteamVR render resolution / per-application resolution
- SteamVR motion smoothing
- SteamVR refresh-rate settings
- SteamVR dashboard settings
- SteamVR video bitrate/streaming settings
- SteamVR OpenXR runtime setting
- SteamVR chaperone/boundary settings

Those belong to **SteamVR’s compositor/runtime**, and wiVRn is **bypassing** that.

### What controls wiVRn quality instead

For wiVRn, the important settings are:

- wiVRn headset settings: refresh rate, render resolution, codec, bitrate, foveated encoding, post-processing
- wiVRn dashboard/server settings
- OpenXR runtime selection / wiVRn launch parameters
- xrizer/OpenComposite choice for OpenVR games
in-game graphics settings
- Proton/game launch options

## 1) Prerequisite: Get and configure Flatpak with Flathub, if you haven’t already got them

```bash
sudo apt update
sudo apt install flatpak
```

> It’ll tell you if you already have it.

Make sure Flathub is configured as the place to get Flatpaks on your system. You can check by:

```bash
flatpak remotes
```

> If you have it, it’ll say “flathub” under name, and “system” under Options in Terminal response.

If you don’t have it, add it:

```bash
flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
```

## 2) Install WiVRn on Linux Mint

```bash
flatpak install flathub io.github.wivrn.wivrn -y
```

> Once, done it’ll say “Installation complete.” at the bottom of Terminal output.

## 3) Install the WiVRn app on your Quest 3 from the in-headset Meta store

> Just search for WiVRn - it’s the only app with that name, and its icon is a dragonling with a VR headset on.

> If you open the app at this or a later point, the "enable microphone permission" prompt will pop up in-headset. Allow.

## 4) Open WiVRn desktop app and complete Getting Started steps

Keep clicking Next until you get to the **Important information** screen.
- Note down the Steam games launch options text by copying it and saving it somewhere. It should be the same as what I have, which is:

```bash
PRESSURE_VESSEL_IMPORT_OPENXR_1_RUNTIMES=1 PRESSURE_VESSEL_FILESYSTEMS_RW=/var/lib/flatpak/app/io.github.wivrn.wivrn %command%
```

- Note down the startup steps and PIN, which may be different for each instance of the app.

Now you can safely click Skip and Finish, to get to the main WiVRn dashboard screen that will appear each time you open the app.

**Right-click the still-open WiVRn desktop app in the panel or dock and select Pin to Panel / Keep in Dock.

## 5) Ensure Connectivity Between Quest 3 and desktop WiVRn app:

Three common issues that can be encountered are:

- i) The PC not appearing in the Quest 3 WiVRn app
- ii) Port 5353/UDP being blocked by the firewall
- iii) The Quest 3 WiVRn app can see your Linux Mint PC but cannot connect, due to port 9757 being blocked

Here's how to fix these potential issues easily:

> Note: Your Mint install may already have avahi-daemon installed. Issuing these commands will not reinstall it, nor overwrite the service configuration.

```bash
sudo apt install avahi-daemon
sudo systemctl enable --now avahi-daemon
systemctl status avahi-daemon
```

> The last command should respond with Active status "active (running)". Tap "Q" to return to Terminal prompt.

Now, open the necessary firewall ports:

```bash
sudo ufw allow 5353/udp
sudo ufw allow 9757/tcp
sudo ufw allow 9757/udp
sudo ufw reload
sudo ufw status verbose
```

## 6) Ensure Steam Games will run via WiVRn instead of just launching on your flatscreens

- Open the WiVRn desktop app, if not open.
- If there's still a firewall warning with a "fix" button, click it and enter your user password.
- Now, right-click every SteamVR game you want to try to play via WiVRn, and in Properties, enter this launch option line from Step 4 above:

```bash
PRESSURE_VESSEL_IMPORT_OPENXR_1_RUNTIMES=1 PRESSURE_VESSEL_FILESYSTEMS_RW=/var/lib/flatpak/app/io.github.wivrn.wivrn %command%
```

## 7) Make VR game audio come through the Quest 3 speakers instead of desktop

First install the audio controller:

```bash
sudo apt install pavucontrol
```

Then, 
- Connect to WiVRn desktop from the Quest 3 WiVRn app
- With the connection established, launch pavucontrol from the Cinnamon Menu, by searching for "pavucontrol" or "PulseAudio Volume Control" which is the app's actual name on the (GUI) desktop.
- Before changing anything, right-click the app icon on the Cinnamon panel (or dock if you have one) and select Pin To Panel (or Keep in Dock), for easy audio switching later on.
- In Output Devices, set WiVRn as the DEFAULT by clicking the green checkmark to the right of the WiVRn entry, which is last on the list of output devices, for me.
- In Input Devices, select WiVRn (microphone) as the default, in the same way, if the microphone is needed.
- On the headset, enable microphone permission if it pops up.
- You can now safely close the PulseAudio Volume Control app on the destkop, and return to WiVRn in your headset.


Now, follow the step in step 8 below to connect and play a VR game.

> Note: To access the WiVRn menu while in VR, click the two Quest 3 thumbsticks down at the same time.

## Reference 2.1: Wireless WiVRn Connection Steps, Every Time

> Ensure your Quest 3 and PC are on the same network, ideally with the PC connected via Ethernet cable, and with a 5 or 6 GHz wireless network.

The startup steps are (for Wireless):

- 1) Start the WiVRn app on desktop.
- 2) Start WiVRn on Quest 3.
- 3) Connect to the PC from the headset.
- 4) Enter PIN shown from this screen (this is only necessary the first time, as the apps remember the pairing).
- 5) Start a VR application on the PC.

## 8) Troubleshooting the connection

If, after setup and initial successful connection, there are connection issues,

- Close both WiVRn apps
- Launch the app on desktop
- Launch the app on Quest 3
- Ensure on the desktop app that the server "running" button is ON

## 9) WiVRn usage guide

> To **MOVE any WiVRn windows**, in-headset, point your touch controller at it, hold the grab button, and move it.

> To **open the WiVRn menu while in game**, click in both thumbsticks.

> To **quit the current game** from the WiVRn menu, open it and click the red "X" on the first screen.

The above is all you need on the Linux side to get started playing PCVR games on Quest 3 using WiVRn wirelessly. 

But, **you may want smoother, higher fidelity graphics**, so let's get cabled WiVRn sorted next...

---
## *Navigation*

Next Page: [Reference 2.1: Wireless WiVRn Connection Steps, Every Time](Part-2-WiVRn-Setup-and-Usage#reference-21-wireless-wivrn-connection-steps-every-time)

[← Back to Contents page](VR-on-Linux-Mint-v1.1)