1. Download [oottracker for Windows](https://github.com/fenhl/oottracker/releases/latest/download/oottracker-win64.exe). You can continue with steps 2–5 while it's downloading.
2. Press <kbd>Windows</kbd><kbd>R</kbd> to open the Run window.
    * If you installed RetroArch via Steam, enter `%ProgramFiles(x86)%\Steam\steamapps\common\RetroArch` and click OK.
    * Otherwise, enter `%APPDATA%\RetroArch` and click OK.
3. In the folder that opens, open the text file `retroarch.cfg`.
4. Locate the line that starts with `network_cmd_enable =` and edit it to say `network_cmd_enable = "true"`. Save and close the text file.
5. Open RetroArch. You may see an alert from Windows Firewall. If you do, click Allow.
6. Open the oottracker.exe downloaded in step 1.
7. Right-click on a Medallion to open the menu.
8. Click Connect, wait until the button changes to say Disconnect (this should take less than 5 seconds), then click Back. The tracker should now be updating automatically.

For future play sessions, you will only need to do steps 5–8.

If you need help, please ask in #setup-support on the OoTR Discord.
