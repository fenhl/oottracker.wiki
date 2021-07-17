1. Download [oottracker for macOS](https://github.com/fenhl/oottracker/releases/latest/download/oottracker-mac-intel.dmg). You can continue with steps 2–5 while it's downloading.
2. Open a Finder window, press <kbd>⇧</kbd><kbd>⌘</kbd><kbd>G</kbd>, type `~/Library/Application Support/RetroArch/config`, and click Go.
3. Ctrl-click the file `retroarch.cfg`, select Open With and choose `TextEdit.app`.
4. Locate the line that starts with `network_cmd_enable =` and edit it to say `network_cmd_enable = "true"`. Save and close the text file.
5. Open RetroArch.
6. Open the `.dmg` file downloaded in step 1. It will be mounted as a virtual disk.
7. Copy `OoT Tracker.app` from the virtual disk into your Applications folder (the virtual disk contains a shortcut to it for convenience).
8. Go to your Applications folder, right-click `OoT Tracker.app`, and select Open.
9. You can now unmount the virtual disk and delete the downloaded `.dmg` file.
10. Ctrl-click on a Medallion to open the menu.
11. Click Connect, wait until the button changes to say Disconnect (this should take less than 5 seconds), then click Back. The tracker should now be updating automatically.

For future play sessions, you can launch the OoT Tracker app normally (e.g. via Launchpad).

If you need help, please ask in #setup-support on the OoTR Discord.