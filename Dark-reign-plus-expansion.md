* PlayOnLinux 4.1.10-dev
    - Tested with Wine 1.5.22
    - Install path Program Files/GOG.com/Dark Reign/
    - Shortcuts:
        * Dark Reign - The Rise of the Shadowhand	["Dark Reign - Expansion.exe" ]
        * Manual	["Manual.pdf" ]
        * Readme	["readme.txt" ]
        * Customer Support	["Customer_support.htm" ]
        * Dark Reign - The Future of War	["Dark Reign - Original Game.exe" ]
    - Crashes right away
    - Both .exe are Autohotkey executables
    - DKREIGN.EXE starts, but then doesn't find the CD, and prevents running Single player (no idea how to start expansion)
    - exitcode != 0
    - Problem seems to come from wrappers trying to kill explorer.exe, and Wine not liking it
    - Luckily, this behavior can be disabled by setting registry key:

noexplorerkilling.reg:

    [HKEY_LOCAL_MACHINE\Software\GOG.com\GOGDARKREIGN]
    "WINDOWSXPHOME"="True"

GOG installer v2

* PlayOnLinux 4.2.2-dev
    - Tested with Wine 1.4.1
    - Install path GOG Games/Dark Reign/
    - Shortcuts:
        * Dark Reign	["Dark Reign - Original Game.exe" ]
        * Readme	["readme.txt" ]
        * Manual	["Manual.pdf" ]
        * Dark Reign - The Rise of the Shadowhand	["Dark Reign - Expansion.exe" ]


