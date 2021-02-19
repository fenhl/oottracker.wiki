1. You will need BizHawk version 2.6. To set up BizHawk 2.6 for Multiworld: (instructions taken [from the OoTR wiki](https://wiki.ootrandomizer.com/index.php?title=Multiworld#The_Recommended_Method) and updated for BizHawk 2.6)
    1. Press <kbd>Windows</kbd><kbd>R</kbd> to open the Run window. Enter `powershell` and click OK.
    2. Paste the following into PowerShell, press Return, and then follow the instructions that appear (Say yes when PowerShell prompts you to install the `bizhawk_prereqs.exe` file):
        ```posh
        cd $env:userprofile\downloads;
        Set-ExecutionPolicy Bypass -Scope Process -Force;
        [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072;
        iex ((New-Object System.Net.WebClient).DownloadString('https://raw.githubusercontent.com/fenhl/bizhawk-co-op/bizhawk-2.5.2/bizhawk-co-op.ps1'))
        ```
2. Open your BizHawk folder (the one with `EmuHawk.exe` in it; if you followed the Multiworld instructions above, it will be in your Downloads folder). If there's no folder named `ExternalTools` inside it, create one.
3. Download [oottracker for BizHawk](https://github.com/fenhl/oottracker/releases/latest/download/oottracker-bizhawk-win64.zip).
4. Open the downloaded archive and move the files `OotAutoTracker.dll` and `oottracker.dll` into the `ExternalTools` folder.
5. Open BizHawk (`EmuHawk.exe`).
6. In BizHawk, go to Tools menu → External Tool → OoT autotracker

For future play sessions, you will only need to do steps 5–6.

The BizHawk version of oottracker does not support manual tracking. For that, please see [this article](instructions-manual-windows).

If you need help, please ask in #setup-support on the OoTR Discord.
