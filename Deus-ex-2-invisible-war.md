* PlayOnLinux 4.1.9-dev
    - Tested with Wine 1.5.14
    - Install path Program Files/GOG.com/Deus Ex - Invisible War/
    - Shortcuts:
        * Manual	["manual.pdf" ]
        * Deus Ex - Invisible War	["System/dx2.exe" ]
    - dx2.exe immediately returns with exitcode != 0 but the game goes on fine
    - Some black squares in videos
    - Need to exit game to get correct resolution change
    - Mouse escapes the window
        * MouseWarpOverride=force: the cursor is stuck at center of screen during menus
        * GrabFullScreen=Y seems to work better