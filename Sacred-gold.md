* PlayOnLinux 4.0.19-dev
    - Tested with Wine 1.5.3
    - Install path: Program Files/GOG.com/Sacred Gold/
    - Shortcuts:
        * Dedicated Gameserver	["GameServer.exe" ]
        * Settings	["Config.exe" ]
        * Readme	["Readme.html" ]
        * Manual	["Manual.pdf" ]
        * Map	["Map.pdf" ]
        * Quickstart	["Quickstart.pdf" ]
        * Sacred Gold	["Sacred.exe" ]
    - Need devenum/quartz/amstream to play videos http://bugs.winehq.org/show_bug.cgi?id=16250
        - (Not tested with amstream alone)
    - The AppDB says it has some problems with Wine 1.4.x solved in 1.5.x, sticking with 1.5.15
    - Performance seems worse with 1.5.27

GOG installer v2

* PlayOnLinux 4.2.2-dev
    - Tested with Wine 1.5.15
    - Wine crash on installer exit (invalid parameters received)
    - Install path GOG Games/Sacred Gold/
    - Shortcuts:
        * Sacred Gold	["Sacred.exe" ]
        * Readme	["Readme.html" ]
        * Manual	["Manual.pdf" ]
        * Map	["Map.pdf" ]
        * Quickstart	["Quickstart.pdf" ]
        * Settings	["Config.exe" ]
        * Dedicated Gameserver	["GameServer.exe" ]
    - Wine 1.6.1: crash on game exit
* PlayOnLinux 4.2.5-dev
    - No longer crashes at exit with Wine 1.6.2 (driver issue?)
    - However the framerate is significantly slower than with Wine 1.4.1 (blinks more, noticeably in towns, with lots of NPCs around)
        * Disabling GLSL seems to revert the slowdown, so it must be because of extra features supported by newer Wines