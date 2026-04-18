## How to Add and Pin a Window in-game using Quest 3, ALVR, and WayVR

By default when using Windows SteamVR, there’s usually a `+` button on the bottom panel of the in-headset SteamVR interface, but it’s missing here.

A better and more stable way to add and pin a window is to use **WayVR**. However, it has major limitations because it really prefers WiVRn and Monado’s OpenXR runtime.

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

### Test it with SteamVR

Get into SteamVR in the headset using [Reference 1.1 – Connect Quest 3 to SteamVR over cable using ALVR](Reference-1.1-Connect-Quest-3-to-SteamVR-over-Cable-Using-ALVR).

With SteamVR open in-headset:

1. On desktop, navigate to `~/Applications`.
2. Double-click the WayVR AppImage.
3. In SteamVR settings, go to **Startup / Shutdown**.
4. Under **Choose Startup Overlay Apps**, you should see WayVR.

If it doesn’t appear, exit SteamVR and relaunch it.

### Use WayVR

To open the interface in-game, double tap the **Y** button on your left Quest 3 controller.

### How to open a browser window

1. Open WayVR in-game by double-tapping **Y**.
2. The keyboard will appear and you can twist your left wrist to access the controls.
3. Add a new set using the keyboard hamburger menu.
4. Use your wrist to open the bottom-left icon’s link to Monado.
5. Navigate to apps and choose your browser of choice.

I tested with Ungoogled Chromium, but feel free to test with any browser.

Once selected, that browser will come up.

You can then log in to Twitch or YouTube, for example, to have some accompaniment while gaming in VR. You can float the window anywhere you like.

### Streamer use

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

### Limitations

WayVR using this setup is extremely limited.

For example, a thin and tall Twitch-style chat window is **not** possible without Wayland or WiVRn. Since WiVRn is not included in this version of the guide, this section stays limited to the working ALVR approach.

---
## *Navigation*

Next Page: PART 2: [UEVR Guide for Linux VR](UEVR-Guide-for-Linux-VR)

[← Back to Contents page](VR-on-Linux-Mint-v1.1)