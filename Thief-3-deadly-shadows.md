* PlayOnLinux 4.1.9-dev
    - Tested with Wine 1.5.18
    - Install path Program Files/GOG.com/Thief - Deadly Shadows/
    - Shortcuts:
        * Manual	["manual.pdf" ]
        * Thief - Deadly Shadows	["System/t3.exe" ]
    - black squares in videos
        * Play fine in mplayer
        * So, either a problem with binkw32.dll version (1.5.21.0) (doubtful)
        * Or some problem with Wine integration (color overflow, simple/double buffering... ?)
    - Need mouse capture
    - Stuck once when leaving the game. Oh well
* PlayOnLinux 4.2.2-dev
    - Tested with Wine 1.5.27
    - Same black squares in videos

GOG Installer v2

* PlayOnLinux 4.2.2-dev
    - Tested with Wine 1.4.1
    - complains about sdbinst.exe
    - Install path GOG Games/Thief - Deadly Shadows/
    - Shortcuts:
        * Thief - Deadly Shadows	["System/t3.exe" ]
        * Manual	["manual.pdf" ]
    - Same black squares in videos
    - Got stuck with looping sound when entering building (tutorial); Also when ending the tutorial
        * wine: Unhandled page fault on write access to 0x285e2bdf at address 0x7bc492f8 (thread 0038), starting debugger...
        * wine: Unhandled page fault on write access to 0x019446cc at address 0x7bc484a2 (thread 0038), starting debugger...
    - Tested with Wine 1.6-rc5
    - No crash so far, but mouse can sometimes escape the virtual desktop
        * and GrabFullScreen is already enabled :(
        * Could it fail because the display slows down too much? No, moving the mouse back in, then away again, make it leave the window at the same position
    - Tested with Wine 1.5.18
    - No crash so far, no mouse capture issue
    - Edit: issue with 1.4.1 was due to badly installer video driver on my side, back to 1.4.1
