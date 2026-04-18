# Use WiVRn for Wireless and Cabled SteamVR Quest 3 Gaming

> Introductory information: WiVRn is its own Linux VR streaming stack (instead of ALVR). The desktop side is the WiVRn Flatpak, the headset side is the WiVRn Quest app, and for Steam games you use the launch options shown by the WiVRn dashboard when needed. The Flatpak build already includes xrizer/OpenComposite support for OpenVR compatibility, and WiVRn supports Quest 3 plus Nvidia hardware acceleration including NVENC and Vulkan video encoding.

> The only viable option on Linux Mint is the WiVRn Flatpak, because there seem to only be distro-native options for Arch Linux, Fedora, Gentoo, and NixOS. For all other distros, such as ours, the Flatpak is recommended.

### Prerequisite: Get and configure Flatpak with Flathub, if you haven’t already got them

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

Just search for WiVRn - it’s the only app with that name, and its icon is a dragonling with a VR headset on.

## 4) Open WiVRn desktop app and complete Getting Started steps

Keep clicking Next until you get to the **Important information** screen.
- Note down the Steam games launch options text by copying it and saving it somewhere. It should be the same as what I have, which is:

```bash
PRESSURE_VESSEL_IMPORT_OPENXR_1_RUNTIMES=1 PRESSURE_VESSEL_FILESYSTEMS_RW=/var/lib/flatpak/app/io.github.wivrn.wivrn %command%
```

- Note down the startup steps and PIN, which may be different for each instance of the app.

The startup steps are (for Wireless):

- 1) Start WiVRn on Quest 3
- 2) Connect to (Your PC name)
- 3) Enter PIN shown from this screen.

Now you can safely click Skip and Finish, to get to the main WiVRn dashboard screen that will appear each time you open the app.

(NOTE TO SELF- TRY TO CONNECT WIRELESSLY TOMORROW SUNDAY AND NOTE DOWN ANYTHING THAT NEEDS  NOTING DOWN TO GET IT WORKING - THEN TEST SOME STEAMVR NATIVE GAMES).

The above is all you need on the Linux side to get started with connecting Quest 3 and PC **wirelessly** using WiVRn. 

But, **sometimes you may want higher fidelity graphics**, so...