* PlayOnLinux 4.1.4-dev
    - Tested with Wine 1.5.5
    - Install path Program Files/GOG.com/Space Rangers 2 - Reboot/
    - Shortcuts:
        * Manual	["manual.pdf" ]
        * Configure	["setup.exe" ]
        * Space Rangers 2 - Reboot	["Rangers.exe" ]
    - Crash on entering planet missions: "Exception" "call stack: [unavailable in release] File=..\\..\\..\\LIB\\Base\\Src\\CWStr.cpp Line=601"
        * Fullscreen or windowed
        * Wine 1.4: "Exception" "Access violation at address 013F9D5D in module 'MatrixGame.dll'. Read of address 00000000"
        * dxfullsetup package: works
    - Help badly formatted (content shifted vs. frame)
        * Looks like a browser engine (IE?), installing ie6 packages fixes it
* PlayOnLinux 4.2.2-dev
    - Tested with Wine 1.5.27
    - Install path Program Files/GOG.com/
    - Shortcuts:
        * Manual	["Space Rangers 2 - Reboot/manual.pdf" ]
        * Configure	["Space Rangers 2 - Reboot/setup.exe" ]
        * Space Rangers 2 - Reboot	["Space Rangers 2 - Reboot/Rangers.exe" ]
    - Same crash launching ground combat without native DirectX, no change
    - Help still broken with just Gecko
