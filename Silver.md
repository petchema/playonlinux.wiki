* PlayOnLinux 4.1.9-dev
    - Tested with Wine 1.5.15
    - Install path Program Files/GOG.com/Silver/
    - Shortcuts:
        * Manual	["manual.pdf" ]
        * Silver	["silver.exe" ]
    - Need native quartz (and devenum?) to display correctly
    - Change screen resolution even when virtual desktop is set (but at least do it correctly; may be a 1.5.x improvement - or not: what if I really want the program to be windowed?)
    - Mouse can bump on limits that are not screen boundaries
        * MouseWarpOverride=force seems to work

GOG installer v2

* PlayOnLinux 4.2.2-dev
    - Tested with Wine 1.4.1
    - Install path GOG Games/Silver/
    - Shortcuts:
        * Silver	["silver.exe" ]
        * Manual	["manual.pdf" ]

* PlayOnLinux 4.2.3-dev
    - Tested with Wine 1.6.2
    - Install path GOG Games/Silver/
    - Shortcuts:
        * Silver	["silver.exe" ]
        * Manual	["manual.pdf" ]
    - EXCEPTION: Access violation
        * err:x11settings:X11DRV_ChangeDisplaySettingsEx No matching mode found 1366x768x32 @0! (desktop)
        * Could be related to my setup (dual screen), can't get Wine to just see the resolution of the virtual desktop