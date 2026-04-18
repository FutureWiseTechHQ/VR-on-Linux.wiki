### Clean up unwanted .desktop files from Cinnamon menu

Whenever you make and edit `.desktop` files, already-deleted entries may still appear in Cinnamon search.

If you’ve definitely deleted them everywhere on the filesystem, you can erase those entries with:

```bash
rm ~/.local/share/recently-used.xbel
touch ~/.local/share/recently-used.xbel
rm -rf ~/.cache/menus ~/.cache/cinnamon
cinnamon --replace &
```

Now open **System Settings**, go to **Privacy**, and switch off **Remember recently accessed files**.

---
## *Navigation*

Next Page: [How to Add and Pin a Window in game using Quest 3 ALVR and WayVR](How-to-Add-and-Pin-a-Window-in-game-using-Quest-3-ALVR-and-WayVR)

[← Back to Contents page](VR-on-Linux-Mint-v1.1)