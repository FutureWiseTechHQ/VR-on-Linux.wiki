# Quest 3 PCVR on Nobara 44 with WiVRn — Wired USB Guide

## Table of Contents

1. [Fully update Nobara first](#1-fully-update-nobara-first)
2. [Confirm Wayland](#2-confirm-wayland)
3. [Confirm the NVIDIA driver is working](#3-confirm-the-nvidia-driver-is-working)
4. [Use native Steam](#4-use-native-steam)
5. [Install WiVRn on the Quest 3](#5-install-wivrn-on-the-quest-3)
6. [Use native WiVRn on Nobara — not the Flatpak](#6-use-native-wivrn-on-nobara--not-the-flatpak)
7. [Optional: configure the firewall for WiVRn wireless discovery too](#7-optional-configure-the-firewall-for-wivrn-wireless-discovery-too)
8. [Enable Quest Developer Mode](#8-enable-quest-developer-mode)
9. [Install ADB on Nobara](#9-install-adb-on-nobara)
10. [Identify the Quest USB ID](#10-identify-the-quest-usb-id)
11. [Add the Quest 3 ADB udev rule](#11-add-the-quest-3-adb-udev-rule)
12. [Fix Quest 3 USB protocol errors on Nobara](#12-fix-quest-3-usb-protocol-errors-on-nobara)
13. [Confirm the kernel option loaded](#13-confirm-the-kernel-option-loaded)
14. [Connect the Quest again](#14-connect-the-quest-again)
15. [Start ADB](#15-start-adb)
16. [Authorize the PC inside the Quest](#16-authorize-the-pc-inside-the-quest)
17. [If ADB says port 5037 is already in use](#17-if-adb-says-port-5037-is-already-in-use)
18. [Open WiVRn Dashboard](#18-open-wivrn-dashboard)
19. [Force the Quest to use USB](#19-force-the-quest-to-use-usb)
20. [Click Connect Wired](#20-click-connect-wired)
21. [Manual wired WiVRn fallback](#21-manual-wired-wivrn-fallback)
22. [Test a VR game](#22-test-a-vr-game)
23. [OpenVR games](#23-openvr-games)
24. [Secondary Steam libraries — use a stable mount path](#24-secondary-steam-libraries--use-a-stable-mount-path)
25. [Update Steam's secondary library path](#25-update-steams-secondary-library-path)
26. [Disable Quest 3 wear detection temporarily](#26-disable-quest-3-wear-detection-temporarily)
27. [Disable Quest 3 Wear Detection Automatically](#27-disable-quest-3-wear-detection-automatically)
28. [Install and configure WayVR](#28-install-and-configure-wayvr)
29. [Beat Saber latest-version pause issue — working fix with BSManager 1.40.8](#29-beat-saber-latest-version-pause-issue--working-fix-with-bsmanager-1408)
30. [Arizona Sunshine Remake black-screen fix with xrizer](#30-arizona-sunshine-remake-black-screen-fix-with-xrizer)
31. [Useful diagnostics](#31-useful-diagnostics)
32. [Troubleshooting](#32-troubleshooting)
33. [Known results from this setup](#33-known-results-from-this-setup)
34. [VR Streaming - How to Capture Headset View](#34-vr-streaming---how-to-capture-headset-view)

[Final working ADB check](#final-working-adb-check)

---

This guide explains how to get a **Meta Quest 3 working with PCVR over USB on Nobara 44**, using:

- Nobara 44 KDE / Wayland
- NVIDIA GPU
- Native Steam
- Native WiVRn
- Meta Quest 3
- WiVRn 26.9
- USB-C data cable
- OpenXR
- OpenComposite / other OpenVR compatibility layer where required

This setup does **not require SteamVR for WiVRn itself**.

It was tested successfully with:

- Nobara 44
- KDE Plasma / Wayland
- NVIDIA RTX 5080
- NVIDIA driver 595.99.02
- Quest 3
- WiVRn 26.9 on the Quest
- WiVRn 26.9-2 native Fedora RPM on the PC
- Native Steam
- Beat Saber 1.40.8 via BSManager successfully playing through WiVRn over USB

---

# 1. Fully update Nobara first

Run:

```bash
sudo dnf upgrade --refresh
```

Reboot if a kernel, NVIDIA driver or other major system component was updated:

```bash
systemctl reboot
```

---

# 2. Confirm Wayland

Run:

```bash
echo $XDG_SESSION_TYPE
```

Expected:

```text
wayland
```

---

# 3. Confirm the NVIDIA driver is working

Run:

```bash
nvidia-smi
```

Your NVIDIA GPU should appear normally.

Do not continue troubleshooting VR until normal GPU acceleration is working.

---

# 4. Use native Steam

Use the normal **Nobara/system Steam package**, not Flatpak Steam.

Steam should be able to run ordinary Windows games through Proton before attempting VR.

Installing ProtonPlus and a recent GE-Proton build is optional but useful.

---

# 5. Install WiVRn on the Quest 3

Install **WiVRn from the Meta Store** on the Quest 3.

The PC WiVRn server and Quest WiVRn client should be compatible versions.

This setup was tested with:

```text
Quest:
WiVRn 26.9

PC:
WiVRn 26.9-2
```

---

# 6. Use native WiVRn on Nobara — not the Flatpak

For this setup I strongly recommend the native RPM version.

If you previously installed the Flatpak version, remove it first:

```bash
flatpak uninstall --user io.github.wivrn.wivrn
```

If it says it is not installed, that is fine.

Check what Nobara currently offers:

```bash
dnf info --refresh wivrn
```

At the time this setup was tested, Nobara 44 still offered:

```text
26.6.2
```

while the Quest client was already:

```text
26.9
```

Fedora 44 had the newer native:

```text
26.9-2
```

## If Nobara now offers the same/current version

Simply install it normally:

```bash
sudo dnf install wivrn wivrn-dashboard
```

## If Nobara is still behind

Download the matching **Fedora 44** RPMs for:

```text
wivrn
wivrn-dashboard
```

For this tested setup they were:

```text
wivrn-26.9-2.fc44.x86_64.rpm
wivrn-dashboard-26.9-2.fc44.x86_64.rpm
```

Install them with:

```bash
sudo dnf install ./wivrn-26.9-2.fc44.x86_64.rpm ./wivrn-dashboard-26.9-2.fc44.x86_64.rpm
```

Do not enable an entire Fedora repository over the top of Nobara just to obtain WiVRn.

Verify:

```bash
rpm -q wivrn wivrn-dashboard
```

For the tested setup:

```text
wivrn-26.9-2.fc44.x86_64
wivrn-dashboard-26.9-2.fc44.x86_64
```

---

# 7. Optional: configure the firewall for WiVRn wireless discovery too

This is useful even if USB will be your normal connection.

Make sure firewalld is using the normal public zone:

```bash
sudo firewall-cmd --set-default-zone=public
```

Allow mDNS:

```bash
sudo firewall-cmd --permanent --zone=public --add-service=mdns
```

Allow WiVRn:

```bash
sudo firewall-cmd --permanent --zone=public --add-port=9757/tcp
sudo firewall-cmd --permanent --zone=public --add-port=9757/udp
```

Apply:

```bash
sudo firewall-cmd --reload
```

Enable Avahi for discovery:

```bash
sudo systemctl enable --now avahi-daemon
```

Check:

```bash
sudo firewall-cmd --list-all
```

A reasonable result includes:

```text
services: dhcpv6-client mdns
ports: 9757/tcp 9757/udp
```

There is no reason to disable the firewall.

---

# 8. Enable Quest Developer Mode

Developer Mode is needed for the ADB USB connection used by this setup.

Enable Developer Mode for the Quest through the Meta Horizon app.

On the Quest itself also enable:

```text
Settings
→ Developer
→ MTP Notification
```

Use a proper USB-C **data cable**, not a charge-only cable.

---

# 9. Install ADB on Nobara

Install Android platform tools:

```bash
sudo dnf install android-tools
```

Check:

```bash
adb version
```

---

# 10. Identify the Quest USB ID

Plug the Quest 3 into the PC and run:

```bash
lsusb | grep -i -E '2833|oculus|meta'
```

On the Quest 3 used for this guide the result was:

```text
ID 2833:5018 Oculus VR, Inc. Quest 3
```

Therefore:

```text
Vendor ID:  2833
Product ID: 5018
```

## Important

Do not blindly assume every future Quest firmware will necessarily expose exactly the same product ID.

Use the values reported by your own:

```bash
lsusb
```

The remaining commands in this guide use:

```text
2833:5018
```

because that is what the tested Quest 3 reported.

---

# 11. Add the Quest 3 ADB udev rule

On this Nobara/Fedora 44 setup, having the `adb` executable installed was not enough for reliable Quest USB access.

Create a Quest-specific rule:

```bash
sudo tee /etc/udev/rules.d/51-quest3-adb.rules >/dev/null <<'EOF'
SUBSYSTEM=="usb", ATTR{idVendor}=="2833", ATTR{idProduct}=="5018", MODE="0660", TAG+="uaccess"
EOF
```

Reload udev:

```bash
sudo udevadm control --reload-rules
sudo udevadm trigger
```

Unplug and reconnect the Quest.

---

# 12. Fix Quest 3 USB protocol errors on Nobara

This was the important fix on the tested system.

Before applying it, ADB briefly detected the Quest but then failed with errors similar to:

```text
remote usb: 1 - write terminated: Protocol error
connection terminated: write failed
```

Add a Linux USB quirk for the Quest:

```bash
sudo grubby --update-kernel=ALL --args="usbcore.quirks=2833:5018:k"
```

Verify:

```bash
sudo grubby --info=DEFAULT | grep args
```

You should see:

```text
usbcore.quirks=2833:5018:k
```

The `k` USB quirk disables USB Link Power Management for this particular USB device.

It does **not** disable USB power management globally.

Reboot:

```bash
systemctl reboot
```

---

# 13. Confirm the kernel option loaded

After reboot:

```bash
cat /proc/cmdline
```

Confirm this is present:

```text
usbcore.quirks=2833:5018:k
```

---

# 14. Connect the Quest again

Plug the Quest 3 in.

Nobara/KDE may show:

```text
USB detected
```

and the Quest may also appear in Dolphin/File Manager.

That is fine.

Put the Quest on and make sure it is awake.

---

# 15. Start ADB

Run:

```bash
adb kill-server
adb start-server
adb devices -l
```

The first successful detection may look like:

```text
2G0YC5ZH5Q00GT    unauthorized
```

This is good.

It means Linux and ADB can finally see the Quest.

---

# 16. Authorize the PC inside the Quest

Put the headset on.

You should see:

```text
Allow USB debugging?
```

Enable:

```text
Always allow from this computer
```

Then choose:

```text
Allow
```

Run again:

```bash
adb devices -l
```

The result should now end in:

```text
device
```

For example:

```text
2G0YC5ZH5Q00GT    device usb:11-5.1 product:eureka model:Quest_3 device:eureka
```

At this point ADB over USB is working.

---

# 17. If ADB says port 5037 is already in use

If you see:

```text
could not install *smartsocket* listener: Address already in use
```

clear any competing ADB server:

```bash
sudo pkill -9 -x adb 2>/dev/null || true
```

Check:

```bash
sudo ss -ltnp | grep ':5037' || echo "ADB port is clear"
```

Expected:

```text
ADB port is clear
```

Then start ADB again **as your normal user**:

```bash
adb start-server
adb devices -l
```

Do not normally run the ADB server with `sudo`.

---

# 18. Open WiVRn Dashboard

Launch:

```text
WiVRn Dashboard
```

from the KDE application menu.

Do not use:

```text
flatpak run ...
```

because this guide uses the native RPM version.

With ADB working, WiVRn Dashboard should now expose something similar to:

```text
USB
Connect Wired
```

This was the point where wired support finally became available on the tested setup.

---

# 19. Force the Quest to use USB

For the cleanest test, turn **Wi-Fi OFF on the Quest**.

This prevents WiVRn from silently connecting wirelessly instead.

Keep the USB cable connected.

---

# 20. Click Connect Wired

In WiVRn Dashboard on the PC click:

```text
USB
→ Connect Wired
```

WiVRn should launch/connect on the Quest.

The dashboard should indicate that the headset is connected over the wired connection.

At this point:

```text
Quest 3
↓
USB
↓
ADB / WiVRn wired transport
↓
WiVRn server
↓
OpenXR
↓
Game
```

is working.

---

# 21. Manual wired WiVRn fallback

You normally do **not** need this if the Dashboard's **Connect Wired** button works.

WiVRn also supports the manual ADB method.

For the Meta Store WiVRn client:

```bash
adb reverse tcp:9757 tcp:9757
```

Then:

```bash
adb shell am start -a android.intent.action.VIEW -d "wivrn+tcp://localhost" org.meumeu.wivrn
```

The package name above:

```text
org.meumeu.wivrn
```

is for the Meta Store WiVRn build.

Use the Dashboard button instead when available.

---

# 22. Test a VR game

Keep:

```text
Quest Wi-Fi: OFF
USB: connected
WiVRn: Connected Wired
Steam: running
```

Launch a known VR title.

For this tested setup, several titles are confirmed working over the wired WiVRn connection. The current/latest Beat Saber build had a separate game-specific pause problem; the working Beat Saber solution is documented in Section 29.

If the game appears correctly while Quest Wi-Fi is disabled, you have verified that the VR stream is really travelling over USB.

---

# 23. OpenVR games

WiVRn is an OpenXR runtime.

Some older Steam VR games use OpenVR rather than native OpenXR.

Those games therefore need an OpenVR → OpenXR compatibility layer.

Depending on the WiVRn/system configuration, the dashboard may show something such as:

```text
OpenComposite
```

while the game is running.

Do not assume every OpenVR game is using xrizer simply because xrizer is installed.

Check what WiVRn actually reports for the running game.

Different games can also have different compatibility problems even when the basic WiVRn USB connection itself is working.

---

# 24. Secondary Steam libraries — use a stable mount path

If VR games are stored on another drive, avoid relying on a temporary path such as:

```text
/run/media/username/UUID/
```

The tested secondary NVMe was:

```text
LABEL=1TBnVMe
```

Check yours:

```bash
lsblk -o NAME,FSTYPE,LABEL,UUID,MOUNTPOINTS
```

For this setup the drive was:

```text
nvme1n1p1
ext4
LABEL=1TBnVMe
```

Create a permanent mount point:

```bash
sudo mkdir -p /mnt/1TBnVMe
```

Back up `/etc/fstab`:

```bash
sudo cp /etc/fstab /etc/fstab.backup-before-1TBnVMe
```

Add:

```fstab
LABEL=1TBnVMe /mnt/1TBnVMe ext4 defaults,nofail,x-gvfs-show 0 0
```

Reload systemd:

```bash
sudo systemctl daemon-reload
```

Mount it:

```bash
sudo mount /mnt/1TBnVMe
```

Verify:

```bash
findmnt /mnt/1TBnVMe
```

Example:

```text
TARGET        SOURCE          FSTYPE OPTIONS
/mnt/1TBnVMe /dev/nvme1n1p1 ext4   rw,relatime
```

---

# 25. Update Steam's secondary library path

The Steam library on the tested drive was:

```text
/mnt/1TBnVMe/SteamLibrary
```

First completely exit Steam.

Back up Steam's library configuration:

```bash
cp ~/.steam/steam/steamapps/libraryfolders.vdf \
~/.steam/steam/steamapps/libraryfolders.vdf.backup-before-1TBnVMe
```

Replace the old temporary mount path with the new stable one.

For example:

```bash
sed -i \
's|/run/media/free/c8a30313-304f-4824-af93-70add385078d/SteamLibrary|/mnt/1TBnVMe/SteamLibrary|g' \
~/.steam/steam/steamapps/libraryfolders.vdf
```

Check:

```bash
grep -n '"path"' ~/.steam/steam/steamapps/libraryfolders.vdf
```

Expected example:

```text
"/home/free/.local/share/Steam"
"/mnt/1TBnVMe/SteamLibrary"
```

Start Steam again.

The games on the secondary NVMe should appear as installed without downloading them again.

Then restart WiVRn Dashboard and reconnect the Quest.

---

# 26. Disable Quest 3 wear detection temporarily

This is useful if you want the Quest to remain awake while:

- taking it off temporarily
- testing VR
- developing
- streaming
- troubleshooting
- positioning the headset without wearing it

ADB must already be working.

Check:

```bash
adb devices
```

The Quest must show:

```text
device
```

## Tell the Quest that it is being worn

Run:

```bash
adb shell am broadcast -a com.oculus.vrpowermanager.prox_close
```

This simulates the proximity sensor detecting that the headset is being worn.

The headset should therefore remain active when removed from your face.

## Restore normal proximity-sensor behaviour

Run:

```bash
adb shell am broadcast -a com.oculus.vrpowermanager.automation_disable
```

This returns control to the physical proximity/wear sensor.

## Important warning

Leaving an OLED/LCD headset display active unnecessarily can increase:

- battery drain
- heat
- screen-on time
- potential display wear

Restore normal behaviour when you no longer need the override.

The override may also need to be reapplied after a headset reboot.

---

# 27. Disable Quest 3 Wear Detection Automatically

This one-time setup makes Nobara 44 continuously force an authorised Meta Quest 3 into the **worn** state while the headset is connected and available through USB/ADB.

This is useful for PCVR because removing the Quest from your face can otherwise trigger proximity/wear-detection behaviour that may pause applications, change headset state, or interfere with VR streaming.

After completing this section, you should **not need to run a manual wear-detection command during normal use**.

The setup automatically handles:

- logging into Nobara;
- unplugging and reconnecting the Quest 3;
- rebooting the Quest 3;
- ADB temporarily disappearing and returning;
- Horizon OS resetting the proximity state while the USB/ADB connection itself remains active.

> **Important:** WiVRn's native Meta USB connection and this ADB-based wear-detection fix are separate systems.
>
> WiVRn can be connected and working even when ADB is not.
>
> If the wear-detection fix ever stops working, check `adb devices -l` first.

> **Important:** This fix requires Quest Developer Mode and an authorised USB debugging connection because it uses ADB.
>
> The PC must have been authorised inside the Quest. When prompted, choose **Always allow from this computer**.

> **Important:** The forced-worn state is not a permanent modification to Quest OS.
>
> The Nobara service keeps it effectively automatic by reapplying the command every five seconds while the Quest is available through ADB.

> **Warning:** With the forced-worn state active, removing the headset from your face will no longer make the Quest behave normally according to its proximity sensor.
>
> This can increase battery use and may leave the headset displays active.
>
> Manually power the Quest off when you have finished using it.

---

## Confirm the correct ADB installation

This guide uses Nobara's system ADB from the `android-tools` RPM package.

Check:

```bash
command -v adb
```

Expected:

```text
/usr/bin/adb
```

Check the installed package:

```bash
rpm -q android-tools
```

If it is not installed:

```bash
sudo dnf install android-tools
```

Do **not** hard-code an old manually downloaded Platform Tools location such as:

```text
~/Android/platform-tools/adb
```

unless that file actually exists.

For this Nobara 44 setup, the required ADB binary is:

```text
/usr/bin/adb
```

---

## Confirm that ADB can see the Quest 3

Connect the Quest 3 by USB, make sure it is awake, and run:

```bash
adb devices -l
```

You want a line containing:

```text
device
```

and normally:

```text
model:Quest_3
```

For example:

```text
XXXXXXXXXXXX    device usb:6-2.1 product:eureka model:Quest_3 device:eureka
```

If the status is:

```text
unauthorized
```

put the headset on and approve the USB debugging prompt.

Choose:

```text
Always allow from this computer
```

Then run again:

```bash
adb devices -l
```

WiVRn being connected does **not** prove that this ADB connection is working.

---

## Test the wear-detection command manually

Before creating the automation, confirm that the Quest accepts the command:

```bash
adb shell am broadcast -a com.oculus.vrpowermanager.prox_close
```

Expected output should be similar to:

```text
Broadcasting: Intent { act=com.oculus.vrpowermanager.prox_close flg=0x400000 }
Broadcast completed: result=0
```

Now remove the Quest from your face.

The headset should remain active rather than reacting normally to the physical proximity sensor.

If this direct command works, the Quest-side command and ADB connection are working correctly.

---

## Create the permanent Nobara watcher

Create the local script directory:

```bash
mkdir -p ~/.local/bin
```

Create the watcher:

```bash
cat > ~/.local/bin/quest3-proximity-fix.sh <<'EOF'
#!/usr/bin/env bash

ADB="/usr/bin/adb"

while true; do
    SERIAL="$("$ADB" devices -l 2>/dev/null |
        awk '$2=="device" && /model:Quest_3/ {print $1; exit}')"

    if [ -n "$SERIAL" ]; then
        "$ADB" -s "$SERIAL" shell \
            am broadcast -a com.oculus.vrpowermanager.prox_close \
            >/dev/null 2>&1
    fi

    sleep 5
done
EOF
```

Make it executable:

```bash
chmod +x ~/.local/bin/quest3-proximity-fix.sh
```

### Why the command is repeated every five seconds

Do **not** use a one-shot script that sends `prox_close` only when the Quest first connects.

Horizon OS can reset the proximity state while the Quest remains connected through USB/ADB.

If the command is sent only once, wear detection can therefore become active again without any obvious USB disconnect.

The watcher above deliberately reapplies:

```text
com.oculus.vrpowermanager.prox_close
```

every five seconds while an authorised Quest 3 is available through ADB.

This makes the behaviour significantly more reliable.

---

## Test the watcher manually

Run:

```bash
~/.local/bin/quest3-proximity-fix.sh
```

The script intentionally runs silently.

Leave it running and remove the Quest from your face for at least 10 to 20 seconds.

The headset should remain active.

You can also unplug and reconnect the Quest USB cable.

Once the Quest becomes available through ADB again, the watcher automatically resumes applying the override.

Stop the manual test with:

```text
Ctrl+C
```

---

## Create the systemd user service

Create the user-service directory:

```bash
mkdir -p ~/.config/systemd/user
```

Create the service:

```bash
cat > ~/.config/systemd/user/quest-wear-disable.service <<'EOF'
[Unit]
Description=Keep Quest 3 awake by overriding wear detection
After=default.target

[Service]
Type=simple
ExecStart=%h/.local/bin/quest3-proximity-fix.sh
Restart=always
RestartSec=2

[Install]
WantedBy=default.target
EOF
```

Reload the user systemd configuration:

```bash
systemctl --user daemon-reload
```

Enable the service permanently and start it now:

```bash
systemctl --user enable --now quest-wear-disable.service
```

Restart it once to make sure the current script is the process being used:

```bash
systemctl --user restart quest-wear-disable.service
```

---

## Verify the automatic service

Check:

```bash
systemctl --user status quest-wear-disable.service --no-pager
```

You want:

```text
Active: active (running)
```

This service is deliberately **not** `Type=oneshot`.

It should remain running in the background for the duration of your Nobara login session.

If it says:

```text
inactive (dead)
```

then the automatic watcher is not running correctly.

Also confirm the Quest is visible through ADB:

```bash
adb devices -l
```

You want the Quest status to be:

```text
device
```

---

## No udev service trigger is required

An older version of this setup used a udev rule containing:

```text
SYSTEMD_USER_WANTS
```

to restart a one-shot service whenever a Meta/Oculus USB device appeared.

That is no longer required.

The current `quest-wear-disable.service` is a permanent background watcher.

It stays running even when no Quest is connected and checks every five seconds for an authorised Quest 3.

Therefore:

- the service does not need to be restarted when the Quest reconnects;
- the service does not need a USB product ID;
- the service does not need a udev `SYSTEMD_USER_WANTS` trigger;
- Quest firmware exposing a different USB product ID does not affect the watcher;
- the script identifies the headset through ADB using `model:Quest_3`.

If you already have the basic Meta/Oculus ADB permission rule created earlier in this guide, leave that permission rule in place.

For example:

```udev
SUBSYSTEM=="usb", ENV{DEVTYPE}=="usb_device", ATTR{idVendor}=="2833", MODE="0660", TAG+="uaccess"
```

Do **not** add a service-start trigger to it for this wear-detection automation.

---

## How the automatic system works

When you log into Nobara:

1. `quest-wear-disable.service` starts automatically.
2. It launches `~/.local/bin/quest3-proximity-fix.sh`.
3. The watcher uses `/usr/bin/adb`.
4. Every five seconds it looks for an authorised ADB device reported as `model:Quest_3`.
5. If the Quest is available, it sends:

```text
com.oculus.vrpowermanager.prox_close
```

6. The command is reapplied every five seconds while the Quest remains available.
7. If ADB disappears, the watcher stays alive and simply waits.
8. When ADB returns, the next watcher cycle automatically starts applying the override again.
9. If Horizon OS resets the proximity state without disconnecting ADB, the next five-second cycle reapplies the forced-worn state.

Nothing needs to be manually launched before WiVRn.

---

## Test the fully automatic behaviour

With the service enabled and running:

```bash
systemctl --user status quest-wear-disable.service --no-pager
```

confirm:

```text
Active: active (running)
```

Then test all of the following.

### Test 1 — Remove the headset

With the Quest connected and visible in:

```bash
adb devices -l
```

remove the headset from your face for at least 10 to 20 seconds.

It should remain active.

### Test 2 — Reconnect USB

Disconnect the Quest USB cable.

Wait a few seconds.

Reconnect it.

Do not manually restart the service.

Once:

```bash
adb devices -l
```

shows the Quest as:

```text
device
```

the existing watcher should automatically resume applying the override.

### Test 3 — Reboot the Quest

Reboot the Quest while leaving the PC running.

Do not manually restart the service.

After the Quest has finished booting and ADB returns, the watcher should automatically resume applying the forced-worn state.

---

## Troubleshooting

### WiVRn works but wear detection does not

This can happen because WiVRn and ADB are separate.

Run:

```bash
adb devices -l
```

If the Quest is missing, `offline`, or `unauthorized`, fix the ADB connection first.

The Quest should appear as:

```text
device
```

and normally:

```text
model:Quest_3
```

---

### Direct ADB command works but the automatic service does not

Test:

```bash
adb shell am broadcast -a com.oculus.vrpowermanager.prox_close
```

If you get:

```text
Broadcast completed: result=0
```

and the headset stays awake, the Quest-side command is working.

Now check the service:

```bash
systemctl --user status quest-wear-disable.service --no-pager
```

You want:

```text
Active: active (running)
```

Check that the watcher contains the correct ADB path:

```bash
grep '^ADB=' ~/.local/bin/quest3-proximity-fix.sh
```

Expected:

```text
ADB="/usr/bin/adb"
```

If it points to an obsolete path such as:

```text
/home/YOUR_USERNAME/Android/platform-tools/adb
```

replace the watcher with the version in this section and restart the service:

```bash
systemctl --user restart quest-wear-disable.service
```

---

### Check the service log

Run:

```bash
journalctl --user -u quest-wear-disable.service -n 50 --no-pager
```

The watcher deliberately suppresses the repeated ADB broadcast output, so a quiet journal does **not** mean the command is failing.

The important checks are:

```bash
systemctl --user status quest-wear-disable.service --no-pager
```

showing:

```text
Active: active (running)
```

and:

```bash
adb devices -l
```

showing the Quest as:

```text
device
```

---

## Temporarily restore normal Quest wear detection

First stop the automatic watcher:

```bash
systemctl --user stop quest-wear-disable.service
```

Then restore control to the physical proximity sensor:

```bash
adb shell am broadcast -a com.oculus.vrpowermanager.automation_disable
```

Normal Quest wear-detection behaviour should return.

The service is still enabled, so it will start again automatically the next time you log into Nobara unless you disable it.

---

## Re-enable the forced-worn behaviour

Start the service again:

```bash
systemctl --user start quest-wear-disable.service
```

If the Quest is already connected and authorised through ADB, the watcher should reapply the override within approximately five seconds.

Check:

```bash
systemctl --user status quest-wear-disable.service --no-pager
```

You want:

```text
Active: active (running)
```

---

## Disable the automatic behaviour completely

Disable and stop the service:

```bash
systemctl --user disable --now quest-wear-disable.service
```

Restore normal Quest wear detection:

```bash
adb shell am broadcast -a com.oculus.vrpowermanager.automation_disable
```

If you also want to remove the automation files:

```bash
rm -f ~/.local/bin/quest3-proximity-fix.sh
rm -f ~/.config/systemd/user/quest-wear-disable.service
systemctl --user daemon-reload
```

Do **not** remove the basic Quest ADB udev permission rule if other parts of this guide still use ADB with the Quest.

---

## Security and behaviour notes

This wear-detection automation does **not** require:

- opening firewall ports;
- ADB over Wi-Fi;
- Wireless Debugging;
- Avahi;
- mDNS.

ADB communication for this setup is performed over the USB connection.

Only authorise USB debugging on PCs you trust.

The forced-worn state itself is temporary on the Quest.

A Quest reboot restores its normal device state until the Nobara watcher sees the authorised Quest through ADB again and reapplies the override.

Because the PC-side watcher runs continuously and reapplies the command every five seconds, normal use is effectively automatic.

---

# 28. Install and configure WayVR

WayVR provides a VR desktop/dashboard and overlay that can run alongside WiVRn.

This guide uses the official **WayVR AppImage**, keeps it in a permanent location under the user's home folder, and configures WayVR to use **OpenXR explicitly** when running with WiVRn.

> **Important:** When using WayVR with WiVRn, launch WayVR with both:
>
> ```bash
> --openxr --wait
> ```
>
> The `--openxr` option explicitly tells WayVR to use its OpenXR backend. The `--wait` option allows WayVR to start before WiVRn and wait until the OpenXR runtime becomes available.

---

## Download the WayVR AppImage

Download the latest WayVR AppImage from the official WayVR GitHub releases page.

Once downloaded, create a permanent applications folder:

```bash
mkdir -p ~/Applications
```

Move the downloaded AppImage into it and give it a stable filename:

```bash
mv ~/Downloads/WayVR*.AppImage ~/Applications/WayVR.AppImage
```

Make it executable:

```bash
chmod +x ~/Applications/WayVR.AppImage
```

---

## Why WayVR should be launched with `--openxr`

WayVR supports both **OpenXR** and **OpenVR**.

WiVRn itself provides an **OpenXR runtime**, so WayVR should be explicitly told to use its OpenXR backend.

The recommended command is:

```bash
~/Applications/WayVR.AppImage --openxr --wait
```

Without `--openxr`, WayVR may attempt to initialise through its OpenVR backend instead.

On a WiVRn installation where OpenVR compatibility is provided by OpenComposite, this can result in the following popup:

```text
OpenComposite DLLMain ERROR: Cannot init VR: unsupported apptype 2
```

`apptype 2` refers to an OpenVR overlay application. WayVR can operate as an overlay, but this particular OpenVR/OpenComposite path does not support the application type WayVR is attempting to create.

Explicitly starting WayVR with:

```bash
--openxr
```

avoids this problem by forcing WayVR to communicate directly with the OpenXR runtime supplied by WiVRn rather than trying to initialise through OpenComposite.

The additional:

```bash
--wait
```

option allows WayVR to be started **before WiVRn is connected**. WayVR waits for an OpenXR runtime to become available and then connects when WiVRn starts the VR session.

Therefore, throughout this guide, use:

```bash
~/Applications/WayVR.AppImage --openxr --wait
```

rather than:

```bash
~/Applications/WayVR.AppImage --wait
```

or:

```bash
~/Applications/WayVR.AppImage
```

---

## Create a real KDE application launcher

Create the local applications directory if it does not already exist:

```bash
mkdir -p ~/.local/share/applications
```

Open a new desktop launcher in Kate:

```bash
kate ~/.local/share/applications/wayvr.desktop
```

Paste:

```ini
[Desktop Entry]
Version=1.0
Type=Application
Name=WayVR
Comment=VR desktop and overlay for WiVRn
Exec=/home/YOURUSERNAME/Applications/WayVR.AppImage --openxr --wait
Icon=applications-games
Terminal=false
StartupNotify=true
Categories=Game;Utility;X-WiVRn-VR;
NoDisplay=false
```

Replace:

```text
YOURUSERNAME
```

with your actual Linux username.

For example, if your home directory is:

```text
/home/free
```

then the `Exec` line is:

```ini
Exec=/home/free/Applications/WayVR.AppImage --openxr --wait
```

> **Important:** The `Exec` path in a `.desktop` launcher must be an absolute path. Do not use `~` there.

Save and close Kate.

Make the launcher executable:

```bash
chmod +x ~/.local/share/applications/wayvr.desktop
```

Refresh KDE's application database:

```bash
update-desktop-database ~/.local/share/applications
kbuildsycoca6
```

A warning similar to:

```text
kf.config.core: Created a KConfigGroup on an inaccessible config location ...
```

may appear during `kbuildsycoca6`.

This is unrelated to WayVR and can be ignored if WayVR appears normally in the KDE application menu.

Search the KDE application menu for:

```text
WayVR
```

It should now appear and behave like a normal installed application.

Launching it from the KDE menu will actually run:

```bash
/home/YOURUSERNAME/Applications/WayVR.AppImage --openxr --wait
```

---

## Start WayVR before WiVRn

WayVR can be started before WiVRn and told to wait until the WiVRn OpenXR runtime becomes available.

Run:

```bash
~/Applications/WayVR.AppImage --openxr --wait
```

WayVR will remain waiting until WiVRn establishes an OpenXR session.

You can then:

1. Start WiVRn normally.
2. Connect the Quest 3.
3. Allow WiVRn to establish its OpenXR runtime.
4. WayVR should automatically attach to the VR session.

SteamVR is not required for this setup.

### Important behaviour when using `--wait`

When WayVR is launched from the KDE application menu using:

```bash
--openxr --wait
```

its application icon may appear in the KDE panel briefly and then disappear.

This is expected.

WayVR is still running in the background and waiting for WiVRn's OpenXR runtime.

You can confirm it is running with:

```bash
pgrep -af WayVR
```

or by checking KDE System Monitor.

Once the Quest connects through WiVRn, WayVR should become available inside VR.

---

## Optional: start WayVR automatically at login

If you want WayVR waiting automatically every time you log into Nobara, create a KDE autostart launcher.

Create the autostart directory:

```bash
mkdir -p ~/.config/autostart
```

Open:

```bash
kate ~/.config/autostart/wayvr-wait.desktop
```

Paste:

```ini
[Desktop Entry]
Version=1.0
Type=Application
Name=WayVR Wait
Comment=Start WayVR in OpenXR mode and wait for WiVRn
Exec=/home/YOURUSERNAME/Applications/WayVR.AppImage --openxr --wait
Icon=applications-games
Terminal=false
StartupNotify=false
X-KDE-autostart-after=panel
```

Again, replace:

```text
YOURUSERNAME
```

with your actual username.

For example:

```ini
Exec=/home/free/Applications/WayVR.AppImage --openxr --wait
```

Save and close Kate.

WayVR will then start automatically with the KDE session in **OpenXR wait mode**.

It will wait for WiVRn rather than attempting to initialise through OpenVR/OpenComposite.

To disable automatic startup later, remove the autostart entry:

```bash
rm ~/.config/autostart/wayvr-wait.desktop
```

---

## Recommended configuration

The recommended WayVR configuration for WiVRn is:

```bash
~/Applications/WayVR.AppImage --openxr --wait
```

The two arguments have different purposes:

```text
--openxr
```

Forces WayVR to use its OpenXR backend.

This is important with WiVRn because WiVRn is providing the OpenXR runtime. It also prevents WayVR from accidentally attempting to initialise as an OpenVR overlay through OpenComposite.

```text
--wait
```

Allows WayVR to start before WiVRn's OpenXR runtime is available.

Instead of immediately failing because no active VR runtime exists yet, WayVR waits until WiVRn establishes the VR session.

Together:

```bash
~/Applications/WayVR.AppImage --openxr --wait
```

provides the most predictable behaviour when WayVR is used with WiVRn.

---

## Fixing `OpenComposite DLLMain ERROR: Cannot init VR: unsupported apptype 2`

If WayVR produces:

```text
OpenComposite DLLMain ERROR: Cannot init VR: unsupported apptype 2
```

first make sure an older WayVR process is not still running:

```bash
pkill -f WayVR.AppImage 2>/dev/null
```

Then launch WayVR explicitly using OpenXR:

```bash
~/Applications/WayVR.AppImage --openxr --wait
```

If this fixes the popup, check any KDE launcher or autostart entry and make sure its `Exec=` line also contains:

```text
--openxr --wait
```

For the normal KDE application launcher:

```bash
grep '^Exec=' ~/.local/share/applications/wayvr.desktop
```

Expected:

```text
Exec=/home/YOURUSERNAME/Applications/WayVR.AppImage --openxr --wait
```

For the optional KDE autostart entry:

```bash
grep '^Exec=' ~/.config/autostart/wayvr-wait.desktop
```

Expected:

```text
Exec=/home/YOURUSERNAME/Applications/WayVR.AppImage --openxr --wait
```

For example, with the username `free`:

```text
Exec=/home/free/Applications/WayVR.AppImage --openxr --wait
```

Do **not** leave an older launcher using only:

```text
--wait
```

because this does not explicitly select WayVR's OpenXR backend.

---

## Final recommended setup

For WiVRn on Nobara KDE, configure the normal WayVR application launcher to run:

```bash
/home/YOURUSERNAME/Applications/WayVR.AppImage --openxr --wait
```

Optionally use the same command in the KDE autostart entry.

The resulting startup sequence is:

```text
KDE login
   ↓
WayVR starts with --openxr --wait
   ↓
WayVR waits for an OpenXR runtime
   ↓
WiVRn starts
   ↓
Quest 3 connects
   ↓
WiVRn provides the OpenXR runtime
   ↓
WayVR attaches to WiVRn
```

This avoids the OpenVR/OpenComposite path that can produce:

```text
OpenComposite DLLMain ERROR: Cannot init VR: unsupported apptype 2
```

and allows WayVR to be ready before the Quest 3 is connected.

---

# 29. Beat Saber latest-version pause issue — working fix with BSManager 1.40.8

On the tested Nobara 44 + Quest 3 + WiVRn setup, the current/latest Steam version of Beat Saber launched correctly and rendered correctly, but starting a map immediately left the map permanently paused.

The Beat Saber log showed the game itself entering:

```text
AudioTimeSyncController: state=Stopped->Paused songTime=0
```

while the OpenXR session remained focused.

Forcing the Quest into the worn state did **not** fix the problem.

The working solution was:

```text
Beat Saber 1.40.8
+
BSManager
+
OXR_PARALLEL_VIEWS=0
+
WiVRn
```

This also makes sense for users who prefer custom maps and modded Beat Saber, because BSManager is designed to manage separate Beat Saber versions and their mods.

## Install BSManager on Nobara

Download the current Linux `.rpm` release of BSManager from the official BSManager GitHub releases page.

Install the downloaded RPM with DNF.

For example:

```bash
sudo dnf install ~/Downloads/<BSManager-RPM-filename>.rpm
```

After installation, launch **BSManager** from the KDE application menu.

## Select a Proton version

When BSManager asks for a Proton folder, select the actual version folder rather than the parent `compatibilitytools.d` directory.

A typical GE-Proton installation from ProtonPlus is located under:

```text
/home/YOURUSERNAME/.local/share/Steam/compatibilitytools.d/GE-Proton10-XX
```

If hidden directories are not visible in the file picker, press:

```text
Ctrl + H
```

to show hidden files.

The selected Proton directory should contain files such as:

```text
proton
files/bin/wine64
```

On the tested setup, the latest installed **GE-Proton** build was used successfully.

## Install Beat Saber 1.40.8

In BSManager:

1. Open **Add Versions**.
2. Select **Beat Saber 1.40.8**.
3. Select **Steam** as the platform if asked.
4. Allow BSManager to download/install that version.
5. Select the installed **1.40.8** version.

## Add the required WiVRn launch environment variable

Open BSManager's **Advanced Launch** options for Beat Saber 1.40.8.

Add:

```text
OXR_PARALLEL_VIEWS=0
```

Then:

1. Connect the Quest 3 to WiVRn.
2. Confirm WiVRn is connected over USB.
3. Launch Beat Saber **1.40.8 from BSManager**.
4. Start a map.

On the tested setup, Beat Saber 1.40.8 then played normally instead of remaining permanently paused.

## Custom maps and mods

Once 1.40.8 is confirmed working, use BSManager's mod-management features for that installed version.

This lets you keep the working 1.40.8 VR setup while using custom songs/maps and version-compatible mods without depending on the current Steam Beat Saber build.

> **Important:** Do not remove `OXR_PARALLEL_VIEWS=0` from the working 1.40.8 BSManager configuration unless you are deliberately testing whether a later WiVRn/Beat Saber update has made it unnecessary.

---

# 30. Arizona Sunshine Remake black-screen fix with xrizer

On the tested setup, **Arizona Sunshine Remake** could reach its VR menu through WiVRn/OpenComposite, but entering the actual game resulted in a permanent black screen.

The wired WiVRn connection itself was already known to be working, so the fix was to use **xrizer** for Arizona Sunshine Remake instead of OpenComposite.

This can be done for Arizona only without changing the working global WiVRn/OpenComposite setup for every other game.

## Install xrizer

Enable the Fedora XR SIG xrizer COPR:

```bash
sudo dnf copr enable @xr-sig/xrizer
```

Install xrizer:

```bash
sudo dnf install xrizer
```

Verify:

```bash
rpm -q xrizer
```

A successfully installed package should return an installed `xrizer` version rather than:

```text
package xrizer is not installed
```

## Force Arizona Sunshine Remake to use xrizer

In Steam:

```text
Arizona Sunshine Remake
→ Properties
→ General
→ Launch Options
```

Set the launch options to:

```bash
VR_OVERRIDE=/run/host/usr/lib64/xrizer/runtime PRESSURE_VESSEL_IMPORT_OPENXR_1_RUNTIMES=1 %command%
```

This overrides the OpenVR compatibility layer **for Arizona Sunshine Remake only**.

It does not require changing WiVRn's global OpenComposite configuration.

Reconnect WiVRn if necessary and launch Arizona Sunshine Remake normally from Steam/WiVRn.

On the tested Nobara 44 + Quest 3 setup, Arizona Sunshine Remake then worked correctly through xrizer rather than producing the in-game black screen.

---

# 31. Useful diagnostics

## Confirm Quest USB detection

```bash
lsusb | grep -i -E '2833|oculus|meta'
```

## Confirm ADB

```bash
adb devices -l
```

Healthy result:

```text
device
```

not:

```text
unauthorized
```

and not an empty list.

## Check the Quest USB interface

```bash
lsusb -t
```

## Check kernel command line

```bash
cat /proc/cmdline
```

Look for:

```text
usbcore.quirks=2833:5018:k
```

## Check WiVRn packages

```bash
rpm -q wivrn wivrn-dashboard
```

## Check OpenVR configuration

```bash
cat ~/.config/openvr/openvrpaths.vrpath
```

## Check OpenXR runtime

```bash
cat ~/.config/openxr/1/active_runtime.json
```

## Check WiVRn server logs

The WiVRn Dashboard has a troubleshooting option for opening server logs.

---

# 32. Troubleshooting

## WiVRn only offers Wi-Fi and no Connect Wired button

First check:

```bash
adb devices -l
```

If the Quest does not say:

```text
device
```

fix ADB first.

The wired button appeared on the tested system once ADB was properly authorised.

---

## ADB shows `unauthorized`

Put the Quest on and accept:

```text
Allow USB debugging?
```

Select:

```text
Always allow from this computer
```

Then rerun:

```bash
adb devices -l
```

---

## ADB shows nothing

Check:

```bash
lsusb | grep -i -E '2833|oculus|meta'
```

If Linux sees the Quest but ADB does not:

1. confirm Developer Mode
2. confirm MTP Notification
3. confirm the custom udev rule
4. confirm the USB LPM quirk
5. reconnect the headset
6. restart ADB

```bash
adb kill-server
adb start-server
adb devices -l
```

---

## ADB produces `Protocol error`

The tested Quest 3 needed:

```text
usbcore.quirks=2833:5018:k
```

Add it with:

```bash
sudo grubby --update-kernel=ALL --args="usbcore.quirks=2833:5018:k"
```

and reboot.

---

## Remove the USB quirk

If you ever need to undo it:

```bash
sudo grubby --update-kernel=ALL --remove-args="usbcore.quirks=2833:5018:k"
```

Then reboot.

---

## Wired VR looks bad or acts like Wi-Fi

Turn Quest Wi-Fi completely OFF before connecting.

That makes it obvious whether WiVRn is really using the USB path.

---

## Games on another Steam drive disappear from WiVRn

Make sure the drive:

- mounts before Steam starts
- uses a stable path
- is still registered in Steam
- contains readable `appmanifest_*.acf` files

Check Steam library paths:

```bash
grep -n '"path"' ~/.steam/steam/steamapps/libraryfolders.vdf
```

Avoid changing the Steam library between changing `/run/media/...` paths.

A fixed mount such as:

```text
/mnt/1TBnVMe
```

is much better.

---

## Beat Saber starts but every map remains permanently paused

On the tested setup, the latest/current Beat Saber build entered the level but immediately remained paused at `songTime=0`.

If this matches your problem, use the proven setup in:

```text
Section 29 — Beat Saber latest-version pause issue — working fix with BSManager 1.40.8
```

The working combination was:

```text
Beat Saber 1.40.8
BSManager
OXR_PARALLEL_VIEWS=0
WiVRn
```

---

## Arizona Sunshine Remake menu works but gameplay is a black screen

If Arizona Sunshine Remake reaches its VR menu normally but entering the game produces a permanent black screen, use the xrizer per-game override described in:

```text
Section 30 — Arizona Sunshine Remake black-screen fix with xrizer
```

The working Steam launch option was:

```bash
VR_OVERRIDE=/run/host/usr/lib64/xrizer/runtime PRESSURE_VESSEL_IMPORT_OPENXR_1_RUNTIMES=1 %command%
```

---

## A game starts but has game-specific problems

If the Quest is connected wired and another VR title works, do not immediately blame:

- the USB cable
- ADB
- WiVRn transport
- the NVIDIA driver
- the Steam library mount

OpenVR games may be going through an additional compatibility layer such as OpenComposite.

A menu rendering successfully but a level later producing a black screen can therefore be a game/compatibility-layer problem rather than a broken WiVRn USB connection.

Check what WiVRn reports while that game is running.

---

# 33. Known results from this setup

The final working stack was:

```text
Nobara 44 KDE
    ↓
Wayland
    ↓
NVIDIA proprietary driver
    ↓
Native Steam / Proton
    ↓
Native WiVRn 26.9
    ↓
OpenXR
    ↓
USB
    ↓
Meta Quest 3
```

The crucial fixes were:

1. **Use native WiVRn rather than the Flatpak build.**
2. **Match the PC and Quest WiVRn versions.**
3. **Install/enable ADB access to the Quest.**
4. **Create the correct udev rule for the Quest's actual USB ID.**
5. **Apply `usbcore.quirks=2833:5018:k` to fix the USB transport failure.**
6. **Authorize USB debugging in the Quest.**
7. **Use WiVRn Dashboard → USB → Connect Wired.**
8. **Turn Quest Wi-Fi off when verifying wired operation.**
9. **Use stable LABEL-based mounts for secondary Steam libraries.**
10. **Install WayVR as a permanent AppImage application and optionally start it with `--wait`.**
11. **Use BSManager + Beat Saber 1.40.8 + `OXR_PARALLEL_VIEWS=0` for the Beat Saber permanent-pause issue.**
12. **Use xrizer as a per-game override for Arizona Sunshine Remake if OpenComposite produces a black screen after the menu.**

Once those were done, the Quest 3 successfully connected to WiVRn over USB on Nobara 44 and the tested VR titles below were working.

## Games tested and working

The following games were personally tested and working on this Nobara 44 + Quest 3 + wired WiVRn setup:

- **Arizona Sunshine Remake** — working with the xrizer per-game override described in Section 30.
- **Beat Saber 1.40.8 via BSManager** — working with `OXR_PARALLEL_VIEWS=0`; suitable for the custom-map/modded Beat Saber workflow.
- **Demeo x Dungeons & Dragons: Battlemarked** — tested and working through WiVRn.
- **Electrician Simulator VR** — tested and working through WiVRn.

These are confirmed results from this specific tested setup rather than a claim that every VR title will work identically.

---

# Final working ADB check

```bash
adb devices -l
```

Should look similar to:

```text
2G0YC5ZH5Q00GT    device usb:11-5.1 product:eureka model:Quest_3 device:eureka
```

Then:

```text
WiVRn Dashboard
→ USB
→ Connect Wired
```

And PCVR over USB is ready.

---

# 34. VR Streaming - How to Capture Headset View

WiVRn does not currently provide a normal desktop "VR View" window like SteamVR.

A reliable alternative on Nobara 44 is to mirror the Quest 3 display directly over USB using **scrcpy** while WiVRn continues handling the VR connection.

This allows the headset view to appear as a normal desktop window which can then be captured using OBS Studio or an external capture-card setup.

## Install scrcpy

On Nobara 44:

```bash
sudo dnf install scrcpy
```

The Quest 3 must be connected by USB and authorised for ADB.

You can confirm that ADB sees the headset with:

```bash
adb devices -l
```

## Capture the right-eye VR view

The Quest 3 used for this guide reports a display size of:

```text
4128x2208
```

For streaming, the right eye gave the cleaner-looking view.

Run:

```bash
scrcpy --no-audio --crop=2048:1152:2072:528 --video-bit-rate=40M --max-fps=60
```

This gives a:

```text
2048x1152
16:9
60 FPS maximum
40 Mbit/s scrcpy video stream
```

The scrcpy window can then be maximised on the display being captured.

For the final stream framing, use OBS Studio to make any additional crop required to remove curved lens edges or unwanted borders.

Do not stretch the image. Crop it and then scale it proportionally to the OBS canvas.

For a normal 1080p stream, an OBS canvas of:

```text
1920x1080
```

works well.

> Because scrcpy is mirroring the Quest display itself, visually confirm that no Quest camera passthrough is visible before using the source on a live stream.

---

## Optional - Create a Quest 3 VR View app

Instead of entering the scrcpy command manually every time, it can be added to the KDE application menu as a normal app.

This also makes it pinnable to the Nobara 44 KDE taskbar.

Create the application launcher with:

```bash
mkdir -p ~/.local/share/applications

cat > ~/.local/share/applications/quest-3-vr-view.desktop <<'EOF'
[Desktop Entry]
Type=Application
Name=Quest 3 VR View
Comment=Mirror the Quest 3 right-eye VR view for streaming
Exec=/usr/bin/scrcpy --no-audio --crop=2048:1152:2072:528 --video-bit-rate=40M --max-fps=60
Icon=video-display
Terminal=false
Categories=AudioVideo;Video;
StartupNotify=true
EOF

chmod +x ~/.local/share/applications/quest-3-vr-view.desktop
kbuildsycoca6
```

The KDE application menu should now contain:

```text
Quest 3 VR View
```

Launch it normally from the application menu.

To pin it to the taskbar:

1. Launch **Quest 3 VR View**.
2. Right-click its icon in the KDE taskbar.
3. Select **Pin to Task Manager**.

From then on, the Quest 3 streaming view can be launched directly from the taskbar.
