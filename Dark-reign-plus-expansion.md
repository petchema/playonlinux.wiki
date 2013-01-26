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
    - Both .exe are UPX packed Autohotkey executables
    - Wine 1.2.3: missing MSVCP90.dll
    - starts with:
        * Wine 1.4.1
        * Virtual desktop set to 640x480
        * Win98 compatibility
        * all DLLs from game directory overridden as native,build
        * Start DKREIGN.EXE
    - But then doesn't find the CD when it starts, and prevents running Single player (no idea how to start expansion)
    - exitcode != 0
    - starting DKREIGN.EXE seems to be the only thing that makes a difference

