## Important Note

If, after trying WiVRn, you decide, like me, that ALVR is better in every way, (including for streamers) **remember** to do the following:

- Launch SteamVR on desktop
- Click the horizontal three lines hamburger menu in the small SteamVR popup box
- Click Settings
- Click the OpenXR side tab, and set "Current OpenXR Runtime" to SteamVR
- You can leave any and all **WiVRn launch options** (including combined Nvidia-selecting AND wiVRn-selecting text) just as they are - ALVR still works just fine with them there, on each game's right-click **properties: general** launch options.

> Note: The numbering system continues on from the Mint installation page, onwards, and is kept in this Wiki to replicate the original PDF Guide.

## 7. Install ALVR on Quest 3 from the in-headset store

Install ALVR directly on the Quest 3 from the headset store.

## 8. Enable Developer Mode on the Quest 3

Use the Meta Horizon app on your phone and make sure **Developer Mode** is enabled for the headset.

## 9. Install ALVR on Linux Mint

Install the Linux ALVR streamer on the PC.

Go to:

<https://github.com/alvr-org/ALVR/wiki/Installation-guide>

Read the instructions for **Manually installing ALVR streamer** for Linux.

1. Download `alvr_streamer_linux.tar.gz` from the linked download page.
2. Extract it by right-clicking it, opening with Archive Manager, clicking **Extract**, choosing your home folder, creating a new folder called `VRonMint`, and extracting to there.
3. Right-click empty space in the `VRonMint` folder and click **Open in Terminal**. Then run:

```bash
./bin/alvr_dashboard
```

This opens the ALVR Setup Wizard.

Click **Next** until you get to the Firewall page. Click **Add firewall rules**. If successful, a line of feedback appears at the bottom saying **Setting firewall rules succeeded!** Click **Next**.

Keep clicking next until you reach the ALVR Dashboard screen which has a prompt to start SteamVR, and lists things like Wired Connection, New Wireless Devices, and Trusted Wireless Devices.

## Make ALVR into a real app

Open Terminal and enter:

```bash
xed ~/.local/share/applications/alvr-dashboard.desktop
```

Paste in the following, replacing `(YourUsername)` with your actual home folder username:

```ini
[Desktop Entry]
Version=1.0
Type=Application
Name=ALVR Desktop
Comment=Launch & Play SteamVR on Linux
Exec=/home/(YourUsername)/VRonMint/alvr_streamer_linux/bin/alvr_dashboard
Icon=alvr
Terminal=false
Categories=Utility;
```

Save and close the text editor.

> Note: `Exec` must be an absolute path. It cannot be relative.

Now update the app database, and restart Cinnamon:

```bash
update-desktop-database ~/.local/share/applications
cinnamon -r &
```

Now you can search for ALVR in the Menu, launch it, and pin it to the panel or dock for easier access.

## 10. Network setup for best wireless quality

> Skip straight to the cabled section if you only want to ever use a cabled connection to your Quest 3, for example if your Wi-Fi network is not dedicated or strong.

ALVR recommends:

- the PC on wired Ethernet
- the headset on 5 GHz / 802.11ac or better
- both connected to the same router

So your ideal setup is:

- PC → Ethernet to router
- Quest 3 → Wi-Fi 6/6E to same router

## 11. How to play SteamVR-native games on Quest 3

> Note: This is using the default public version of SteamVR at the time of writing.

Open Steam.

Add this to the launch options box for SteamVR via **SteamVR → right-click → Properties**:

```bash
__GLX_VENDOR_LIBRARY_NAME=nvidia \
__NV_PRIME_RENDER_OFFLOAD=1 \
VK_DRIVER_FILES=/usr/share/vulkan/icd.d/nvidia_icd.json \
~/.steam/debian-installation/steamapps/common/SteamVR/bin/vrmonitor.sh %command%
```

Next, **only if you have two GPUs** (one CPU-based, one dedicated), right-click each SteamVR native game and add this launch option:

```bash
__NV_PRIME_RENDER_OFFLOAD=1 \
__VK_LAYER_NV_optimus=NVIDIA_only \
__GLX_VENDOR_LIBRARY_NAME=nvidia \
VK_DRIVER_FILES=/usr/share/vulkan/icd.d/nvidia_icd.json \
%command%
```

Launch SteamVR, then still on PC open SteamVR settings, go to **OpenXR**, and set SteamVR as the current OpenXR runtime.

On later launch attempts, if SteamVR launches and crashes, make sure you’ve quit out of ALVR on the Quest 3 first, then try again.

First, as an initial setup, start SteamVR once to establish initial files, then quit it.

---
## *Navigation*

Next Page: [Reference 1.0 - Wireless ALVR Startup Steps, each time](Reference-1.0-Wireless-ALVR-Startup-Steps-Each-Time)

[← Back to Contents page](VR-on-Linux-Mint-v1.2)