Go back home: [[How To Disable Quest 3 Wear Detection on Linux Mint, Debian, and Windows]]

# Quest 3 PCVR Wear Detection Fix — Windows 10 / 11

This guide disables the Quest 3 headset proximity / wear-detection behaviour while using PCVR on Windows 10 or Windows 11.

The purpose is to stop the Quest from sleeping, changing state, or interfering with an active PCVR session when the headset is briefly removed from your face, which is even more important for streaming stability.

The working solution uses Google's current ADB Platform Tools and sends the Quest power manager this broadcast:

```text
com.oculus.vrpowermanager.prox_close
```

Windows then runs a hidden PowerShell watcher which:

- detects an authorised `model:Quest_3` over ADB,
- sends `prox_close` once for that connection,
- waits while the Quest remains connected,
- resets when the Quest disconnects,
- and automatically reapplies the override after the Quest reconnects or reboots.

No automation application needs to run inside the Quest.

---

## Contents

- [Why this method](#why-this-method)
- [1. Prepare the Quest 3](#1-prepare-the-quest-3)
- [2. Open Windows PowerShell and create the working directory](#2-open-windows-powershell-and-create-the-working-directory)
- [3. Download Google's current Platform Tools](#3-download-googles-current-platform-tools)
- [4. Connect and authorise the Quest 3](#4-connect-and-authorise-the-quest-3)
- [5. If Windows does not see Quest 3 in ADB](#5-if-windows-does-not-see-quest-3-in-adb)
- [6. Test the wear-detection override manually](#6-test-the-wear-detection-override-manually)
- [7. Create the automatic PowerShell watcher](#7-create-the-automatic-powershell-watcher)
- [8. Test the watcher manually](#8-test-the-watcher-manually)
- [9. Make the watcher start automatically at sign-in](#9-make-the-watcher-start-automatically-at-sign-in)
- [10. Verify the Scheduled Task](#10-verify-the-scheduled-task)
- [11. Verify the watcher log](#11-verify-the-watcher-log)
- [How automatic operation works](#how-automatic-operation-works)
- [Restore normal Quest proximity behaviour](#restore-normal-quest-proximity-behaviour)
- [Turn the automatic override back on](#turn-the-automatic-override-back-on)
- [Disable and remove the automatic watcher](#disable-and-remove-the-automatic-watcher)
- [ADB troubleshooting](#adb-troubleshooting)
- [Notes](#notes)
- [References](#references)

---

## Why this method

An earlier solution attempted to use MacroDroid directly inside the Quest.

MacroDroid is **not proven malware**, but on the tested Quest 3 its behaviour was unacceptable and malware-like.

After MacroDroid was closed, the Quest's Android ActivityTaskManager logs showed its foreground process repeatedly launching:

```text
com.arlosoft.macrodroid/.DummyActivity
```

The activity was repeatedly started, displayed and closed every few tenths of a second.

Inside the headset this appeared as phantom windows continually popping in and out.

The problem occurred:

- before any proximity macro had been created,
- on a freshly installed MacroDroid,
- and with more than one MacroDroid version.

Android also reported that stricter background-activity-launch hardening would normally block these repeated starts.

Once MacroDroid was removed, the direct ADB `prox_close` command prevented the unwanted headset-lift switching without producing the phantom-window behaviour.

For that reason this Windows solution keeps the automation entirely on the PC.

---

## 1. Prepare the Quest 3

Before beginning:

1. Enable **Developer Mode** for the Quest.
2. Keep the Quest awake.
3. Use a USB cable capable of data transfer.
4. Connect the Quest to the Windows PC.
5. Accept the **Allow USB debugging** request inside the headset.
6. Select **Always allow from this computer** if that option is offered.

Once the PC has been authorised, the debugging prompt does not need to appear every time the Quest reconnects.

---

## 2. Open Windows PowerShell and create the working directory

Open **Windows PowerShell**.

The complete setup will be stored under your Windows Local AppData directory.

Run:

```powershell
$Base = Join-Path $env:LOCALAPPDATA "Quest3ProximityFix"
```

Create the directory:

```powershell
New-Item -ItemType Directory -Force -Path $Base | Out-Null
```

Define the temporary ZIP location:

```powershell
$Zip = Join-Path $env:TEMP "platform-tools-latest-windows.zip"
```

---

## 3. Download Google's current Platform Tools

Download Google's current Windows Platform Tools directly from Google:

```powershell
Invoke-WebRequest -Uri "https://dl.google.com/android/repository/platform-tools-latest-windows.zip" -OutFile $Zip
```

Remove any previous copy of the extracted Platform Tools from this setup directory:

```powershell
Remove-Item -Recurse -Force (Join-Path $Base "platform-tools") -ErrorAction SilentlyContinue
```

Extract the downloaded archive:

```powershell
Expand-Archive -Path $Zip -DestinationPath $Base -Force
```

Define the ADB executable:

```powershell
$Adb = Join-Path $Base "platform-tools\adb.exe"
```

Check ADB:

```powershell
& $Adb version
```

The ADB executable is now stored under:

```text
%LOCALAPPDATA%\Quest3ProximityFix\platform-tools\adb.exe
```

---

## 4. Connect and authorise the Quest 3

Connect the Quest 3 and keep it awake.

Restart Google's ADB server:

```powershell
& $Adb kill-server
```

Start it again:

```powershell
& $Adb start-server
```

Check attached devices:

```powershell
& $Adb devices -l
```

Continue only when Quest 3 appears with:

```text
device
```

and:

```text
model:Quest_3
```

For example:

```text
2G0YC5ZH5Q00GT    device product:eureka model:Quest_3
```

If the device shows:

```text
unauthorized
```

put the Quest on and accept the USB debugging authorisation request.

---

## 5. If Windows does not see Quest 3 in ADB

Install Meta's official Oculus ADB driver.

Official Meta download page:

https://developers.meta.com/horizon/downloads/package/oculus-adb-drivers/

Download the driver package and extract it.

Locate:

```text
android_winusb.inf
```

Right-click it and choose:

```text
Install
```

After installation:

1. Disconnect the Quest.
2. Reconnect it.
3. Keep it awake.
4. Approve USB debugging if required.

Then restart ADB:

```powershell
& $Adb kill-server
```

```powershell
& $Adb start-server
```

Check again:

```powershell
& $Adb devices -l
```

---

## 6. Test the wear-detection override manually

Before creating any automation, test the actual Quest command.

Run:

```powershell
& $Adb shell am broadcast -a com.oculus.vrpowermanager.prox_close
```

You should receive output resembling:

```text
Broadcasting: Intent { act=com.oculus.vrpowermanager.prox_close }
Broadcast completed: result=0
```

Briefly remove the Quest from your face.

The headset should remain in its current PCVR state instead of reacting normally to the wear/proximity sensor.

### Test restoring normal behaviour

Run:

```powershell
& $Adb shell am broadcast -a com.oculus.vrpowermanager.automation_disable
```

Normal proximity behaviour should return.

Reapply the override before continuing:

```powershell
& $Adb shell am broadcast -a com.oculus.vrpowermanager.prox_close
```

---

## 7. Create the automatic PowerShell watcher

Define the watcher location:

```powershell
$WatcherPath = Join-Path $Base "Quest3-Proximity-Watcher.ps1"
```

Now create the watcher entirely from PowerShell:

```powershell
$Watcher = @'
$adb = Join-Path $env:LOCALAPPDATA "Quest3ProximityFix\platform-tools\adb.exe"
$log = Join-Path $env:LOCALAPPDATA "Quest3ProximityFix\watcher.log"
$appliedTo = ""

while ($true) {
    try {
        $questLine = & $adb devices -l 2>$null |
            Where-Object { $_ -match '\bdevice\b' -and $_ -match 'model:Quest_3' } |
            Select-Object -First 1

        if ($questLine) {
            $serial = ($questLine -split '\s+')[0]

            if ($appliedTo -ne $serial) {
                & $adb -s $serial shell am broadcast -a com.oculus.vrpowermanager.prox_close | Out-Null

                if ($LASTEXITCODE -eq 0) {
                    Add-Content -Path $log -Value "$(Get-Date -Format s) proximity override applied to $serial"
                    $appliedTo = $serial
                }
            }
        }
        else {
            if ($appliedTo) {
                Add-Content -Path $log -Value "$(Get-Date -Format s) Quest disconnected"
            }

            $appliedTo = ""
        }
    }
    catch {
        Add-Content -Path $log -Value "$(Get-Date -Format s) watcher error: $($_.Exception.Message)"
    }

    Start-Sleep -Seconds 2
}
'@
```

Write the watcher to disk:

```powershell
Set-Content -Path $WatcherPath -Value $Watcher -Encoding UTF8
```

The watcher now exists at:

```text
%LOCALAPPDATA%\Quest3ProximityFix\Quest3-Proximity-Watcher.ps1
```

---

## 8. Test the watcher manually

Before making it automatic, run it directly:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File $WatcherPath
```

If the Quest is connected and authorised, the watcher should detect it and apply:

```text
com.oculus.vrpowermanager.prox_close
```

The PowerShell window will remain running.

That is correct.

The watcher checks ADB every two seconds but sends `prox_close` only once for that Quest connection.

Stop the manual test with:

```text
Ctrl+C
```

---

## 9. Make the watcher start automatically at sign-in

The watcher will be started by Windows Task Scheduler whenever the current Windows user signs in.

Create the task action:

```powershell
$Action = New-ScheduledTaskAction -Execute "powershell.exe" -Argument "-NoProfile -WindowStyle Hidden -ExecutionPolicy Bypass -File `"$WatcherPath`""
```

Get the current Windows user:

```powershell
$CurrentUser = [System.Security.Principal.WindowsIdentity]::GetCurrent().Name
```

Create an at-logon trigger:

```powershell
$Trigger = New-ScheduledTaskTrigger -AtLogOn -User $CurrentUser
```

Create the task settings:

```powershell
$Settings = New-ScheduledTaskSettingsSet -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries -StartWhenAvailable -ExecutionTimeLimit ([TimeSpan]::Zero) -MultipleInstances IgnoreNew
```

Register the task:

```powershell
Register-ScheduledTask -TaskName "Quest 3 Proximity Fix" -Action $Action -Trigger $Trigger -Settings $Settings -Description "Applies Quest 3 prox_close whenever the headset connects over ADB." -Force
```

Start it immediately:

```powershell
Start-ScheduledTask -TaskName "Quest 3 Proximity Fix"
```

The automatic setup is now installed.

---

## 10. Verify the Scheduled Task

Run:

```powershell
Get-ScheduledTask -TaskName "Quest 3 Proximity Fix" | Get-ScheduledTaskInfo
```

The task should exist and should not report a configuration error.

You can also view it in:

```text
Task Scheduler
```

under the task name:

```text
Quest 3 Proximity Fix
```

---

## 11. Verify the watcher log

Check the watcher log:

```powershell
Get-Content (Join-Path $Base "watcher.log") -Tail 20
```

With Quest 3 connected, you should eventually see something resembling:

```text
2026-08-20T21:00:00 proximity override applied to 2G0YC5ZH5Q00GT
```

If the Quest disconnects, you may see:

```text
2026-08-20T21:05:00 Quest disconnected
```

---

## How automatic operation works

From now on:

```text
Windows user signs in
        ↓
Task Scheduler starts the hidden PowerShell watcher
        ↓
Watcher checks Google's ADB every two seconds
        ↓
Quest 3 appears
        ↓
model:Quest_3 detected
        ↓
prox_close broadcast sent once
        ↓
Wear detection remains overridden
```

If the Quest remains connected, the command is **not** repeatedly transmitted.

When the Quest disconnects:

```text
Quest disappears from ADB
        ↓
Watcher clears its stored connection state
```

When the Quest reconnects or reboots:

```text
Quest appears again
        ↓
Watcher detects model:Quest_3
        ↓
prox_close is automatically reapplied
```

Nothing needs to be launched manually before using PCVR.

---

## Restore normal Quest proximity behaviour

If you have opened a new PowerShell session since installation, first recreate these variables:

```powershell
$Base = Join-Path $env:LOCALAPPDATA "Quest3ProximityFix"
```

```powershell
$Adb = Join-Path $Base "platform-tools\adb.exe"
```

Stop the automatic watcher:

```powershell
Stop-ScheduledTask -TaskName "Quest 3 Proximity Fix" -ErrorAction SilentlyContinue
```

Restore normal Quest proximity behaviour:

```powershell
& $Adb shell am broadcast -a com.oculus.vrpowermanager.automation_disable
```

The Quest should now respond normally when removed from your face.

---

## Turn the automatic override back on

Start the watcher again:

```powershell
Start-ScheduledTask -TaskName "Quest 3 Proximity Fix"
```

If the Quest is connected, the watcher will detect it and apply `prox_close`.

---

## Disable and remove the automatic watcher

If you want to completely remove the Windows automation, first define the base directory if this is a fresh PowerShell window:

```powershell
$Base = Join-Path $env:LOCALAPPDATA "Quest3ProximityFix"
```

Stop the task:

```powershell
Stop-ScheduledTask -TaskName "Quest 3 Proximity Fix" -ErrorAction SilentlyContinue
```

Remove it from Task Scheduler:

```powershell
Unregister-ScheduledTask -TaskName "Quest 3 Proximity Fix" -Confirm:$false
```

Remove the Quest proximity-fix directory:

```powershell
Remove-Item -Recurse -Force $Base
```

This removes:

```text
Platform Tools
Quest3-Proximity-Watcher.ps1
watcher.log
```

from the `Quest3ProximityFix` working directory.

---

## ADB troubleshooting

If the Quest stops appearing in ADB, open PowerShell and recreate the paths:

```powershell
$Base = Join-Path $env:LOCALAPPDATA "Quest3ProximityFix"
```

```powershell
$Adb = Join-Path $Base "platform-tools\adb.exe"
```

Restart ADB:

```powershell
& $Adb kill-server
```

```powershell
& $Adb start-server
```

Check devices:

```powershell
& $Adb devices -l
```

The Quest should appear with:

```text
device
```

and:

```text
model:Quest_3
```

If it appears as:

```text
unauthorized
```

put the headset on and approve USB debugging.

If it does not appear at all:

1. Keep the Quest awake.
2. Disconnect and reconnect the USB cable.
3. Try another USB port.
4. Confirm the cable supports data.
5. Confirm Quest Developer Mode is enabled.
6. Install or reinstall Meta's official Oculus ADB driver.

Official driver page:

https://developers.meta.com/horizon/downloads/package/oculus-adb-drivers/

---

## Notes

The `prox_close` and `automation_disable` broadcasts are community-discovered Quest power-management functions rather than documented public Meta end-user commands.

A future Horizon OS update could therefore change or remove this behaviour.

The key advantage of this setup is:

**Nothing additional runs inside the Quest.**

Windows uses the already-authorised ADB connection to apply the Quest power-manager state whenever the headset connects.

The PowerShell watcher checks every two seconds, but it does **not** send the proximity command every two seconds.

It sends the command once per Quest connection and waits until the Quest disconnects before allowing it to be applied again.

---

## References

Google Android SDK Platform Tools:

https://developer.android.com/tools/releases/platform-tools

Meta Oculus ADB Drivers:

https://developers.meta.com/horizon/downloads/package/oculus-adb-drivers/

Microsoft ScheduledTasks PowerShell documentation:

https://learn.microsoft.com/powershell/module/scheduledtasks/

---

Go back home: [[How To Disable Quest 3 Wear Detection on Linux Mint, Debian, and Windows]]