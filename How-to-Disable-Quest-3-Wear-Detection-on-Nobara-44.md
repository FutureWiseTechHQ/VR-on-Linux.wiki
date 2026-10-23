# Quest 3 PCVR Wear Detection Fix — Nobara 44

This guide disables the Meta Quest 3 proximity / wear-detection behaviour while the headset is connected to a Nobara 44 PC.

The purpose is to stop the Quest from sleeping, changing state, pausing VR, or otherwise reacting when the headset is temporarily removed from your face during PCVR.

The Linux PC automatically detects an authorised Quest 3 over USB and repeatedly sends:

```bash
com.oculus.vrpowermanager.prox_close
```

while the headset remains connected.

The watcher reapplies the override every five seconds. This is intentional: Horizon OS can reset the proximity state while the Quest remains connected, so sending the command only once per connection is not reliable enough.

When the Quest disconnects, the watcher simply waits. When it reconnects or finishes rebooting and returns to ADB, the override is automatically applied again.

> [!IMPORTANT]
> WiVRn 26.9's native Meta USB connection does **not** require Quest Developer Mode.
>
> This wear-detection fix **does** require Developer Mode because it uses ADB to send the proximity command to the Quest.

> [!WARNING]
> With wear detection disabled, removing the headset from your face will no longer automatically put it to sleep.
>
> This can increase battery use and can leave the displays active when the headset is not being worn.
>
> Manually power the headset off when you have finished using it.

---

## Contents

1. Install Android Platform Tools
2. Enable Quest Developer Mode and USB debugging
3. Add the Quest USB permission rule
4. Connect and authorise the Quest 3
5. Test the wear-detection override
6. Restore normal wear detection
7. Create the automatic watcher
8. Test the watcher
9. Create the systemd user service
10. Verify automatic operation
11. Temporarily restore normal behaviour
12. Re-enable the automatic override
13. Permanently remove the automatic override
14. Troubleshooting

---

# 1. Install Android Platform Tools

Nobara 44 is Fedora-based and provides ADB through the `android-tools` package.

Nobara normally recommends installing RPM/system packages through its **DNF App Center**.

Search for:

```text
android-tools
```

and install it.

Alternatively, the command-line equivalent is:

```bash
sudo dnf install android-tools
```

Check that ADB is installed:

```bash
adb version
```

You can also check the installed RPM:

```bash
rpm -q android-tools
```

ADB should be located at:

```text
/usr/bin/adb
```

Check:

```bash
command -v adb
```

Expected output:

```text
/usr/bin/adb
```

> [!IMPORTANT]
> This guide deliberately uses `/usr/bin/adb`.
>
> Do **not** hard-code an old manually downloaded Platform Tools path such as `~/Android/platform-tools/adb` unless that file actually exists.
>
> If `command -v adb` returns `/usr/bin/adb`, use the system binary.

---

# 2. Enable Quest Developer Mode and USB debugging

Although WiVRn's native USB mode does not require Developer Mode, this wear-detection automation uses ADB and therefore does.

Make sure:

- Quest Developer Mode is enabled.
- The Quest 3 is awake and unlocked.
- A USB data cable is connected directly to the PC.
- USB debugging is enabled/authorised.
- ADB over Wi-Fi is **not required**.

This guide uses wired USB only.

---

# 3. Add the Quest USB permission rule

Fedora 44's `android-tools` package provides ADB but does not install general Android udev rules.

Create a rule specifically for Meta/Oculus USB devices.

Meta/Oculus USB vendor ID:

```text
2833
```

Run:

```bash
sudo tee /etc/udev/rules.d/51-oculus-quest.rules >/dev/null <<'EOF'
SUBSYSTEM=="usb", ENV{DEVTYPE}=="usb_device", ATTR{idVendor}=="2833", MODE="0660", TAG+="uaccess"
EOF
```

Reload udev:

```bash
sudo udevadm control --reload-rules
sudo udevadm trigger
```

Now physically disconnect the Quest USB cable and reconnect it.

This rule uses the desktop user's active-session permissions and does not require creating a `plugdev` group.

---

# 4. Connect and authorise the Quest 3

Restart ADB:

```bash
adb kill-server
adb start-server
```

Check connected devices:

```bash
adb devices -l
```

The Quest should appear with:

```text
device
```

and normally:

```text
model:Quest_3
```

For example:

```text
XXXXXXXXXXXX    device product:eureka model:Quest_3
```

If you see:

```text
unauthorized
```

put the Quest on.

A USB debugging permission prompt should appear.

Choose:

```text
Always allow from this computer
```

and approve it.

Then run again:

```bash
adb devices -l
```

You want the headset status to be:

```text
device
```

---

# 5. Test the Quest wear-detection override

Run:

```bash
adb shell am broadcast -a com.oculus.vrpowermanager.prox_close
```

Expected output should be similar to:

```text
Broadcasting: Intent { act=com.oculus.vrpowermanager.prox_close }
Broadcast completed: result=0
```

Now remove the Quest from your face.

The headset should remain active rather than changing state because of the proximity sensor.

This command makes the Quest behave as though the proximity sensor is still detecting that the headset is being worn.

It does **not** prevent:

- manually pressing the power button;
- manually shutting down the Quest;
- the battery running flat.

---

# 6. Restore normal wear detection

To immediately hand control back to the physical proximity sensor:

```bash
adb shell am broadcast -a com.oculus.vrpowermanager.automation_disable
```

To disable wear detection again:

```bash
adb shell am broadcast -a com.oculus.vrpowermanager.prox_close
```

---

# 7. Create the automatic watcher

The watcher runs in your normal Nobara user session.

It uses the system ADB binary installed by Nobara's `android-tools` package:

```text
/usr/bin/adb
```

It checks for an authorised Quest 3 and, while the headset is available through ADB, reapplies `prox_close` every five seconds.

This repeated application is deliberate. A one-shot command applied only when the Quest first connects can stop being effective if Horizon OS later resets the proximity state without disconnecting ADB.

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
    quest_serial="$("$ADB" devices -l 2>/dev/null | awk '$2=="device" && /model:Quest_3/ {print $1; exit}')"

    if [ -n "$quest_serial" ]; then
        "$ADB" -s "$quest_serial" shell \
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

---

# 8. Test the watcher

Run:

```bash
~/.local/bin/quest3-proximity-fix.sh
```

The watcher intentionally runs silently.

Leave it running, remove the Quest from your face, and wait at least 10 to 20 seconds.

The headset should remain active rather than reacting to the proximity sensor.

Because the watcher reapplies `prox_close` every five seconds, it also recovers automatically if Horizon OS resets the proximity state while ADB remains connected.

You can also disconnect and reconnect the Quest USB cable. Once the Quest becomes available to ADB again, the watcher resumes applying the override automatically.

Stop the manual test with:

```text
Ctrl+C
```

---

# 9. Create the systemd user service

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

---

# 10. Verify automatic operation

Check the service:

```bash
systemctl --user status quest-wear-disable.service
```

You want:

```text
Active: active (running)
```

Press:

```text
q
```

to leave the status viewer.

The setup is now automatic.

The watcher itself is intentionally quiet, so an empty or uneventful journal is not a failure.

The important check is that the service remains:

```text
Active: active (running)
```

and that:

```bash
adb devices -l
```

continues to show the Quest as `device`.

Remove the headset from your face for at least 10 to 20 seconds to verify the behaviour.

---

# How the automatic system works

When you log into Nobara:

1. The `quest-wear-disable.service` user service starts.
2. The service launches `~/.local/bin/quest3-proximity-fix.sh`.
3. The watcher uses `/usr/bin/adb`.
4. Every five seconds it checks for an authorised Quest 3.
5. If the Quest is available through ADB, it sends:

```text
com.oculus.vrpowermanager.prox_close
```

6. Repeating the command every five seconds keeps the override applied even if Horizon OS resets the proximity state while the headset remains connected.
7. Removing the headset from your face therefore does not trigger the normal wear-detection behaviour.
8. If USB or ADB disconnects, the watcher keeps running and waits.
9. When the Quest reconnects or finishes rebooting and becomes available through ADB again, the next watcher cycle reapplies the override.

Nothing needs to be manually launched before WiVRn.

WiVRn being connected does **not** prove that ADB is connected. If this fix stops working, always check:

```bash
adb devices -l
```

The Quest must appear with status:

```text
device
```

---

# 11. Temporarily restore normal wear detection

Stop the automatic watcher:

```bash
systemctl --user stop quest-wear-disable.service
```

Then restore control to the physical proximity sensor:

```bash
adb shell am broadcast -a com.oculus.vrpowermanager.automation_disable
```

Normal Quest wear detection should immediately return.

---

# 12. Re-enable the automatic override

Start the watcher again:

```bash
systemctl --user start quest-wear-disable.service
```

If the Quest is already connected and authorised through ADB, the watcher should reapply the override within approximately five seconds.

Check that it is running:

```bash
systemctl --user status quest-wear-disable.service --no-pager
```

You want:

```text
Active: active (running)
```

---

# 13. Permanently disable the automatic override

Disable and stop the service:

```bash
systemctl --user disable --now quest-wear-disable.service
```

Then restore normal Quest behaviour:

```bash
adb shell am broadcast -a com.oculus.vrpowermanager.automation_disable
```

If you also want to remove the files:

```bash
rm -f ~/.local/bin/quest3-proximity-fix.sh
rm -f ~/.config/systemd/user/quest-wear-disable.service
systemctl --user daemon-reload
```

To remove the Quest-specific udev permission rule:

```bash
sudo rm -f /etc/udev/rules.d/51-oculus-quest.rules
sudo udevadm control --reload-rules
```

Disconnect and reconnect the Quest afterward.

---

# 14. Troubleshooting

## Linux does not see the Quest at all

Check for Meta/Oculus USB hardware:

```bash
lsusb | grep -i 2833
```

Meta/Oculus uses vendor ID:

```text
2833
```

Check USB topology:

```bash
lsusb -t
```

If nothing with vendor ID `2833` appears, check:

- the USB cable supports data;
- the Quest is powered on;
- the USB port works;
- the cable is connected directly rather than through a problematic hub.

---

## Quest appears in lsusb but not ADB

Check the udev rule:

```bash
cat /etc/udev/rules.d/51-oculus-quest.rules
```

It should contain:

```text
SUBSYSTEM=="usb", ENV{DEVTYPE}=="usb_device", ATTR{idVendor}=="2833", MODE="0660", TAG+="uaccess"
```

Reload the rules:

```bash
sudo udevadm control --reload-rules
sudo udevadm trigger
```

Disconnect and reconnect the Quest.

Restart ADB:

```bash
adb kill-server
adb start-server
adb devices -l
```

---

## ADB says unauthorized

Run:

```bash
adb devices -l
```

If the Quest shows:

```text
unauthorized
```

put the headset on and approve the USB debugging request.

If the prompt does not appear:

1. Disconnect USB.
2. Restart the Quest.
3. Make sure Developer Mode is still enabled.
4. Reconnect USB.
5. Run:

```bash
adb kill-server
adb start-server
adb devices -l
```

---

## Check whether the automatic watcher sees the Quest

First confirm ADB itself can see the headset:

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

Then check the service:

```bash
systemctl --user status quest-wear-disable.service --no-pager
```

You want:

```text
Active: active (running)
```

The watcher intentionally suppresses the repeated ADB broadcast output, so do not expect a new journal entry every five seconds.

To test the actual Quest command directly, run:

```bash
adb shell am broadcast -a com.oculus.vrpowermanager.prox_close
```

Expected output should be similar to:

```text
Broadcasting: Intent { act=com.oculus.vrpowermanager.prox_close flg=0x400000 }
Broadcast completed: result=0
```

If this direct command works but the automatic watcher does not, confirm the script contains:

```text
ADB="/usr/bin/adb"
```

and not an obsolete user-local path such as:

```text
$HOME/Android/platform-tools/adb
```

On this Nobara 44 setup, the working system ADB binary is `/usr/bin/adb`.

---

## USB3 `Protocol error`, `error: closed`, or repeated ADB disconnects

Only use this section if USB3 ADB is actually unstable.

Possible symptoms:

```text
error: closed
Protocol error
errno = 71
```

or repeated ADB read/write failures.

First check the Quest USB ID:

```bash
lsusb | grep -i 2833
```

Quest 3 has been observed using IDs including:

```text
2833:5012
```

and:

```text
2833:5013
```

Check the negotiated USB speed:

```bash
lsusb -t
```

A USB3 connection should normally show a SuperSpeed value such as:

```text
5000M
```

### Optional: disable USB Link Power Management for the Quest IDs

Do this only if you are actually experiencing USB3 instability.

Back up the GRUB defaults:

```bash
sudo cp -a /etc/default/grub /etc/default/grub.before-quest-usb-fix
```

Edit:

```bash
sudoedit /etc/default/grub
```

Find the existing:

```text
GRUB_CMDLINE_LINUX=
```

and add:

```text
usbcore.quirks=2833:5012:k,2833:5013:k
```

inside the existing quoted kernel command line.

Do **not** delete the existing Nobara/NVIDIA kernel arguments.

Regenerate the Fedora/Nobara GRUB configuration:

```bash
sudo grub2-mkconfig -o /boot/grub2/grub.cfg
```

Reboot:

```bash
systemctl reboot
```

After reboot, verify:

```bash
cat /proc/cmdline
```

You should see:

```text
usbcore.quirks=2833:5012:k,2833:5013:k
```

The Linux USB `k` quirk disables USB Link Power Management for those specific Quest USB IDs.

It does not intentionally force the Quest down to USB2.

---

# Security notes

This guide does **not** require:

- opening any firewall ports;
- Avahi;
- mDNS;
- ADB over Wi-Fi;
- wireless debugging.

ADB communication is performed over the USB cable.

For a wired-only setup, leave **ADB over Wi-Fi / Wireless Debugging disabled**.

Only authorise USB debugging on PCs you trust.

---

# Important behaviour note

The wear-detection override is intentionally temporary on the Quest itself.

A Quest reboot restores its normal device state.

The Nobara watcher handles this by sending the override every five seconds while the authorised Quest is available through ADB.

This also protects against the Quest resetting the proximity state during an otherwise uninterrupted USB/ADB connection.

This makes the PC-side behaviour effectively automatic without permanently modifying the Quest operating system.