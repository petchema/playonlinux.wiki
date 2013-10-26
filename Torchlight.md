- GOG has a separate patch to improve compatibility with Mods
* PlayOnLinux 4.1.8-dev
    - A script exists and works. Wine version (1.1.44) is old though
    - Tested with Wine 1.5.12
    - Install path Program Files/GOG.com/Torchlight/
    - Shortcuts:
        * Manual	["TorchlightManual.pdf" ]
        * Torchlight	["Torchlight.exe" ]
    - Highlighted texts are unreadable (black on black instead of yellow on black)
    - Crash on return to menu into msvcr90.dll
    - More options are enabled with 1.5.12, need to check what were the settings with 1.1.44 to try to determine if issues are regressions or problem with new features
        - Installing with existing script then changing Wine version to 1.5.12 works, so the script must be fixing things
        - Seems that install POL_Install_vcrun2008 before the game is what does the trick

GOG Installer v2

* PlayOnLinux 4.2.2-dev
    - Tested with Wine 1.4.1
    - Install path: GOG Games/Torchlight/
    - Shortcuts:
        * Torchlight	["Torchlight.exe" ]
        * Manual	["TorchlightManual.pdf" ]
