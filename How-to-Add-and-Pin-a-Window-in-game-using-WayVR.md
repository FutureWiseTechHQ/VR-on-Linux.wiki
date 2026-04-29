## How to Add and Pin a Window in-game using WayVR

By default when using Windows SteamVR, there’s usually a `+` button on the bottom panel of the in-headset SteamVR interface, but it’s missing here on Linux.

The best way I've found to add and pin a window is to use **WayVR**. However, it has major limitations with ALVR because it really prefers WiVRn. This page of the Guide is for each runtime method...

### Install WayVR

Go to:

<https://github.com/wayvr-org/wayvr>

Click **Releases** and download the latest AppImage. For example:

`WayVR-v26.2.1-x86_64.AppImage`

Download it to:

`~/Applications/`

Give it execute permissions:

```bash
chmod +x ~/Applications/WayVR*.AppImage
```

You can check the permissions with:

```bash
ls -l ~/Applications/
```

You should see the AppImage marked executable, such as `-rwxr-xr-x`.

Double-click the file in the file manager to start it.

## ALVR instructions

### Test it with SteamVR

Get into SteamVR in the headset using [Reference 1.1 – Connect Quest 3 to SteamVR over cable using ALVR](Reference-1.1-Connect-Quest-3-to-SteamVR-over-Cable-Using-ALVR).

With SteamVR open in-headset:

1. On desktop, navigate to `~/Applications`.
2. Double-click the WayVR AppImage.
3. In SteamVR settings, go to **Startup / Shutdown**.
4. Under **Choose Startup Overlay Apps**, you should see WayVR.

If it doesn’t appear, exit SteamVR and relaunch it.

## WiVRn instructions

1. Launch the WiVRn desktop app, then click Settings
2. Click Autostart application and click Custom
3. Click Browse, and navigate to ~/Applications/ folder, and double-click the WayVR... AppImage file
4. Click OK to return to the main WiVRn dashboard view
5. Use the usual WiVRn steps to connect Quest 3 and PC and launch into the WiVRn dashboard in headset.
6. If the dashboard isn't open in headset, click in both thumbsticks at the same time
7. You'll only see WayVR as a running application. To access your VR games, click the START left-side tab button.
8. Launch a game.



### Use WayVR

To open the interface in-game, double tap the **Y** button on your left Quest 3 controller. 

Double-tapping **B** on the right controller also works.

### How to open a browser window

1. Open WayVR in-game by double-tapping **Y**.
2. The keyboard will appear and you can twist your left wrist to access the controls.
3. Add a new set using the keyboard hamburger menu.
4. Use your wrist to open the bottom-left icon’s link to Monado.
5. Navigate to apps and choose your browser or app of choice.

For ALVR, with its WayVR limitations, I tested with Ungoogled Chromium, but feel free to test with any browser.

Once selected, that browser will come up.

You can then log in to Twitch or YouTube, for example, to have some accompaniment while gaming in VR. You can float the window anywhere you like.

## Streamer use

If you are a streamer, log in to Twitch, go to your chat, click the cog, and pop out a chat window.

Then you have two options:

#### A. Float it above your normal field of view

Grab and move the window to above where you normally look.

#### B. Attach it near your left hand

1. Grab and move it with your right controller somewhere past your left controller’s wrist.
2. Click its edit button near the close button.
3. Select the balloon icon for positioning.
4. Choose **Follow the left hand**.
5. Twist your left wrist slightly to the right.
6. Use your right controller to position the window to the left of your left hand.
7. Untwist your wrist again so that the window stays fairly hidden during normal gameplay.

### Limitations when using ALVR with WayVR

WayVR using this setup is extremely limited.

For example, a thin and tall Twitch-style chat window is **not** possible when using ALVR.

## If using WiVRn

If you're coming from the new WiVRn part of this guide, you have much more functionality with WayVR than with ALVR.

If you're a streamer and want to pin a thin and tall window in the environment or your wrist:

- Select the app to use such as a browser or a chat application (Dipi recommends the java based Chatty app)
- Choose all the options on the right of the setup window (e.g. tall, etc)
- Once the app is launched, pin it to somewhere in your view or connected to your twisted wrist so that when you twist your wrist back the app window appears.

---
## *Navigation*

Option 1: [Part 2: WiVRn Setup and Usage](Part-2-WiVRn-Setup-and-Usage)

Option 2: [Part 3: UEVR Guide for Linux VR](UEVR-Guide-for-Linux-VR)

[← Back to Contents page](VR-on-Linux-Mint-v1.2)