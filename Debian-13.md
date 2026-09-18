Go back home: [[How To Disable Quest 3 Wear Detection on Linux Mint, Debian, and Windows]]

## Contents

- [How it works](#how-it-works)
- [Why not MacroDroid?](#why-not-macrodroid)
- [1. Install the Debian prerequisites](#1-install-the-debian-prerequisites)
- [2. Check your `plugdev` group](#2-check-your-plugdev-group)
- [3. Download Google's current Platform Tools](#3-download-googles-current-platform-tools)
- [4. Prepare the Quest 3](#4-prepare-the-quest-3)
- [5. Test the wear-detection override](#5-test-the-wear-detection-override)
- [6. Test restoring normal behaviour](#6-test-restoring-normal-behaviour)
- [7. Create the automatic Quest watcher](#7-create-the-automatic-quest-watcher)
- [8. Test the watcher manually](#8-test-the-watcher-manually)
- [9. Create the automatic systemd user service](#9-create-the-automatic-systemd-user-service)
- [10. Verify the service](#10-verify-the-service)
- [Normal operation](#normal-operation)
- [ADB troubleshooting](#adb-troubleshooting)
- [Fix Linux USB permissions](#fix-linux-usb-permissions)
- [USB3 `error: closed`, `errno 71` or timeout fix](#usb3-error-closed-errno-71-or-timeout-fix)
- [Disable USB3 Link Power Management for Quest](#disable-usb3-link-power-management-for-quest)
- [Temporarily restore normal Quest wear detection](#temporarily-restore-normal-quest-wear-detection)
- [Turn automatic wear-detection blocking back on](#turn-automatic-wear-detection-blocking-back-on)
- [Permanently disable the automatic fix](#permanently-disable-the-automatic-fix)
- [Remove the automatic service completely](#remove-the-automatic-service-completely)
- [Notes](#notes)

---

# Quest 3 PCVR Wear Detection Fix — Debian 13 KDE

This is a complete setup from a fresh Debian 13 installation.

It assumes your normal VR environment such as Steam, SteamVR and ALVR is already installed, but assumes:

* ADB is not installed.
* Google Platform Tools have not been downloaded.
* No Quest-specific scripts exist.
* No systemd Quest service exists.
* No Quest udev rules have been manually created.

The goal is to stop Quest 3 from sleeping or changing state when the headset is briefly removed during PCVR.

No additional application needs to be installed on the Quest.

---

## How it works

The Quest power manager accepts this broadcast:

```bash
com.oculus.vrpowermanager.prox_close
```

This forces the proximity state used for headset-worn behaviour.

Debian automatically watches for an authorised Quest 3 over ADB.

When the Quest appears, Debian sends `prox_close` once.

When the Quest disconnects or reboots, the watcher resets and automatically sends it again after the Quest reconnects.

---

## Why not MacroDroid?

MacroDroid was tested as an earlier solution.

It is **not proven malware**, but its behaviour on the tested Quest 3 was unacceptable and malware-like.

After the app was closed, Android's ActivityTaskManager showed MacroDroid repeatedly launching:

```text
com.arlosoft.macrodroid/.DummyActivity
```

The activity was started and displayed over and over every few tenths of a second.

In the headset this appeared as phantom windows continually popping in and out.

This happened:

* before any proximity macro existed,
* on a freshly installed MacroDroid,
* and with more than one MacroDroid version.

Once MacroDroid was removed, the direct `prox_close` ADB command worked normally and the phantom pop-ins disappeared.

The Debian solution therefore keeps all automation on the PC.

---

## 1. Install the Debian prerequisites

Open **Konsole** from your normal KDE desktop.

You do **not** need to enter a TTY.

Update Debian:

```bash
sudo apt update
```

Install the required tools:

```bash
sudo apt install wget unzip android-sdk-platform-tools-common
```

`android-sdk-platform-tools-common` provides Linux Android USB/udev support.

We deliberately do **not** rely on Debian's packaged `adb` executable.

Instead we use Google's current Platform Tools.

---

## 2. Check your `plugdev` group

Run:

```bash
id
```

Look for:

```text
plugdev
```

If it is already present, continue.

If it is not present:

```bash
sudo usermod -aG plugdev "$USER"
```

Log out of KDE and log back in.

You can immediately return to your normal graphical KDE desktop.

Confirm:

```bash
id
```

You should now see:

```text
plugdev
```

---

## 3. Download Google's current Platform Tools

Create a permanent directory:

```bash
mkdir -p ~/.local/share/quest3-adb
```

Enter it:

```bash
cd ~/.local/share/quest3-adb
```

Download Google's latest Linux Platform Tools archive:

```bash
wget https://dl.google.com/android/repository/platform-tools-latest-linux.zip
```

Extract it:

```bash
unzip -o platform-tools-latest-linux.zip
```

ADB will now be located at:

```text
~/.local/share/quest3-adb/platform-tools/adb
```

Verify it:

```bash
~/.local/share/quest3-adb/platform-tools/adb version
```

---

## 4. Prepare the Quest 3

On Quest:

1. Enable Developer Mode.
2. Keep the headset awake.
3. Connect it to the Debian PC using a USB data cable.
4. If asked to allow USB debugging, approve it.
5. Select **Always allow from this computer** if that option is available.

Restart Google's ADB server:

```bash
~/.local/share/quest3-adb/platform-tools/adb kill-server
```

```bash
~/.local/share/quest3-adb/platform-tools/adb start-server
```

Check attached devices:

```bash
~/.local/share/quest3-adb/platform-tools/adb devices -l
```

You want something resembling:

```text
2G0YC5ZH5Q00GT    device product:eureka model:Quest_3
```

The important parts are:

```text
device
```

and:

```text
model:Quest_3
```

If you see:

```text
unauthorized
```

put on the Quest and approve USB debugging.

If you previously selected **Always allow**, the authorisation dialog may not appear again.

That is normal.

---

## 5. Test the wear-detection override

Run:

```bash
~/.local/share/quest3-adb/platform-tools/adb shell am broadcast -a com.oculus.vrpowermanager.prox_close
```

Expected output resembles:

```text
Broadcasting: Intent { act=com.oculus.vrpowermanager.prox_close }
Broadcast completed: result=0
```

Briefly remove the Quest.

The headset should remain in its current PCVR state rather than reacting normally to the proximity/wear sensor.

---

## 6. Test restoring normal behaviour

Run:

```bash
~/.local/share/quest3-adb/platform-tools/adb shell am broadcast -a com.oculus.vrpowermanager.automation_disable
```

Normal proximity behaviour should return.

Reapply the override:

```bash
~/.local/share/quest3-adb/platform-tools/adb shell am broadcast -a com.oculus.vrpowermanager.prox_close
```

Once both commands have been verified, continue.

---

## 7. Create the automatic Quest watcher

Create the script directory:

```bash
mkdir -p ~/.local/bin
```

Create the watcher:

```bash
cat > ~/.local/bin/quest3-proximity-fix.sh <<'EOF'
#!/usr/bin/env bash

ADB="$HOME/.local/share/quest3-adb/platform-tools/adb"
applied_to=""

while true; do
    quest_serial="$("$ADB" devices -l 2>/dev/null | awk '$2=="device" && /model:Quest_3/ {print $1; exit}')"

    if [ -n "$quest_serial" ]; then
        if [ "$applied_to" != "$quest_serial" ]; then
            echo "Quest 3 detected: $quest_serial"

            if "$ADB" -s "$quest_serial" shell am broadcast -a com.oculus.vrpowermanager.prox_close; then
                echo "Quest 3 wear detection override applied."
                applied_to="$quest_serial"
            fi
        fi
    else
        if [ -n "$applied_to" ]; then
            echo "Quest 3 disconnected."
        fi

        applied_to=""
    fi

    sleep 2
done
EOF
```

Make it executable:

```bash
chmod +x ~/.local/bin/quest3-proximity-fix.sh
```

---

## 8. Test the watcher manually

Run:

```bash
~/.local/bin/quest3-proximity-fix.sh
```

With the Quest connected, expect something resembling:

```text
Quest 3 detected: 2G0YC5ZH5Q00GT
Broadcast completed: result=0
Quest 3 wear detection override applied.
```

The script will remain running.

That is correct.

It checks ADB every two seconds but does not continually retransmit the proximity command.

Stop the test with:

```text
Ctrl+C
```

---

## 9. Create the automatic systemd user service

Create the systemd directory:

```bash
mkdir -p ~/.config/systemd/user
```

Create the service:

```bash
cat > ~/.config/systemd/user/quest3-proximity-fix.service <<'EOF'
[Unit]
Description=Quest 3 wear detection override

[Service]
Type=simple
ExecStart=%h/.local/bin/quest3-proximity-fix.sh
Restart=on-failure
RestartSec=3

[Install]
WantedBy=default.target
EOF
```

Reload the systemd user configuration:

```bash
systemctl --user daemon-reload
```

Enable the service permanently and start it immediately:

```bash
systemctl --user enable --now quest3-proximity-fix.service
```

---

## 10. Verify the service

Run:

```bash
systemctl --user status quest3-proximity-fix.service
```

You want:

```text
Active: active (running)
```

Press:

```text
q
```

to exit the status display.

Check the service log:

```bash
journalctl --user -u quest3-proximity-fix.service -n 20 --no-pager
```

With Quest connected you should see something resembling:

```text
Quest 3 detected: ...
Broadcast completed: result=0
Quest 3 wear detection override applied.
```

The installation is complete.

---

## Normal operation

From now on:

```text
Login to Debian KDE
        ↓
systemd user service starts
        ↓
Watcher checks ADB
        ↓
Quest 3 appears
        ↓
model:Quest_3 detected
        ↓
prox_close broadcast sent once
        ↓
Wear detection stays overridden
```

When the Quest disconnects:

```text
Quest disappears from ADB
        ↓
Watcher clears its stored state
```

When the Quest reconnects:

```text
Quest appears again
        ↓
prox_close is automatically reapplied
```

Nothing needs to be launched manually before SteamVR or ALVR.

> You can stop here if everything is working. The rest of this wiki page is just for troubleshooting.

---

## ADB troubleshooting

First check whether Linux physically sees the Quest:

```bash
lsusb | grep 2833
```

The Oculus/Meta USB vendor ID is:

```text
2833
```

Check the USB tree:

```bash
lsusb -t
```

Restart ADB:

```bash
~/.local/share/quest3-adb/platform-tools/adb kill-server
```

```bash
~/.local/share/quest3-adb/platform-tools/adb start-server
```

Check again:

```bash
~/.local/share/quest3-adb/platform-tools/adb devices -l
```

---

## Fix Linux USB permissions

If `lsusb` detects Quest but ADB cannot access it correctly, add a Quest-specific udev rule.

Run:

```bash
sudo tee /etc/udev/rules.d/51-oculus-quest.rules >/dev/null <<'EOF'
SUBSYSTEM=="usb", ENV{DEVTYPE}=="usb_device", ATTR{idVendor}=="2833", MODE="0660", GROUP="plugdev", TAG+="uaccess"
EOF
```

Reload udev:

```bash
sudo udevadm control --reload-rules
```

Physically unplug and reconnect the Quest.

Restart ADB:

```bash
~/.local/share/quest3-adb/platform-tools/adb kill-server
```

```bash
~/.local/share/quest3-adb/platform-tools/adb start-server
```

Check:

```bash
~/.local/share/quest3-adb/platform-tools/adb devices -l
```

---

## USB3 `error: closed`, `errno 71` or timeout fix

> **Do not perform this modification unless USB3 ADB is actually unstable.**

Possible symptoms:

```text
error: closed
```

```text
Protocol error
```

```text
errno = 71
```

ADB may successfully open the Quest before the connection suddenly fails.

Check the Quest USB ID:

```bash
lsusb | grep 2833
```

Quest 3 may appear as:

```text
2833:5012
```

or:

```text
2833:5013
```

`5013` is **not** inherently USB2.

Check actual negotiated speed:

```bash
lsusb -t
```

A Quest branch showing:

```text
5000M
```

is using USB3.

---

## Disable USB3 Link Power Management for Quest

Back up the current GRUB configuration:

```bash
sudo cp -a /etc/default/grub /etc/default/grub.before-quest-fix
```

Edit GRUB:

```bash
sudoedit /etc/default/grub
```

Find:

```text
GRUB_CMDLINE_LINUX_DEFAULT=
```

Add:

```text
usbcore.quirks=2833:5012:k,2833:5013:k
```

For example:

```text
GRUB_CMDLINE_LINUX_DEFAULT="quiet usbcore.quirks=2833:5012:k,2833:5013:k"
```

Save and close.

Update GRUB:

```bash
sudo update-grub
```

Reboot:

```bash
systemctl reboot
```

As soon as Debian returns to KDE, open Konsole again.

Verify:

```bash
cat /proc/cmdline
```

You should see:

```text
usbcore.quirks=2833:5012:k,2833:5013:k
```

Check USB:

```bash
lsusb | grep 2833
```

```bash
lsusb -t
```

Then check ADB:

```bash
~/.local/share/quest3-adb/platform-tools/adb devices -l
```

The Linux USB `k` quirk is the **NO_LPM** quirk.

It prevents USB3 Link Power Management from being used for those Quest USB device IDs.

It does not intentionally force the connection to USB2.

---

## Temporarily restore normal Quest wear detection

First stop the automatic watcher:

```bash
systemctl --user stop quest3-proximity-fix.service
```

Then restore normal Quest proximity behaviour:

```bash
~/.local/share/quest3-adb/platform-tools/adb shell am broadcast -a com.oculus.vrpowermanager.automation_disable
```

---

## Turn automatic wear-detection blocking back on

```bash
systemctl --user start quest3-proximity-fix.service
```

The service will see the connected Quest and apply `prox_close`.

---

## Permanently disable the automatic fix

Disable the service:

```bash
systemctl --user disable --now quest3-proximity-fix.service
```

Restore normal Quest behaviour:

```bash
~/.local/share/quest3-adb/platform-tools/adb shell am broadcast -a com.oculus.vrpowermanager.automation_disable
```

---

## Remove the automatic service completely

```bash
rm -f ~/.config/systemd/user/quest3-proximity-fix.service
```

```bash
rm -f ~/.local/bin/quest3-proximity-fix.sh
```

Reload systemd:

```bash
systemctl --user daemon-reload
```

The Google Platform Tools can be kept for future Quest/ADB work.

If you also want to remove them:

```bash
rm -rf ~/.local/share/quest3-adb
```

---

## Notes

The `prox_close` and `automation_disable` broadcasts are community-discovered Quest power-management functions rather than documented public Meta end-user commands.

A future Horizon OS update could therefore change or remove this behaviour.

This setup has one major advantage over running an Android automation application inside the Quest:

**Nothing additional runs inside the headset.**

Debian simply uses the already-authorised ADB connection to apply the required Quest power-manager state whenever the headset connects.

Go back home: [[How To Disable Quest 3 Wear Detection on Linux Mint, Debian, and Windows]]