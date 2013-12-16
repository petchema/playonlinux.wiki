* Installs ok
* Need WMP and WVC1DMOD.DLL to play videos
* Playing videos disables in game sound! (Fixed in Wine 1.3.36 :) )
* Unofficial "Two Worlds Control Panel" launcher to control more settings/manage mods, etc.

* PlayOnLinux 4.2.2-dev
    - Tested with Wine 1.5.29
    - Install path Program Files/GOG.com/Two Worlds/
    - Shortcuts:
        * Manual	["Manual.pdf" ]
        * Two Worlds - Network Play	["TwoWorlds.exe" -network]
        * Two Worlds (Radeon 9600)	["TwoWorlds_RADEON.exe" ]
        * Two Worlds - Safe Mode	["TwoWorlds.exe" -safemode]
        * Two Worlds	["TwoWorlds.exe" ]
        * AGEIA PhysX System Tray Icon	["Program Files/AGEIA Technologies/bin/TrayIcon.exe" ]
        * AGEIA PhysX Properties	["windows/system32/PhysX.cpl" ]
    - Crashes after first video with Wine < 1.5.20
        * Used to work with 1.3.36... New nVidia drivers?
    - Visible "atmospheric planes" glitches
        * Fixed with StrictDrawOrdering=enabled, at the expense of some performance

GOG installer v2

* PlayOnLinux 4.2.2-dev
    - Tested with Wine 1.6.1
    - Complains about sdbinst.exe
    - Install path GOG Games/Two Worlds/
    - Shortcuts:
        * Two Worlds	["TwoWorlds.exe" ]
        * Manual	["Manual.pdf" ]
        * Two Worlds - Network Play	["TwoWorlds.exe" -network]
        * Two Worlds (Radeon 9600)	["TwoWorlds_RADEON.exe" ]
        * Two Worlds - Safe Mode	["TwoWorlds.exe" -safemode]
