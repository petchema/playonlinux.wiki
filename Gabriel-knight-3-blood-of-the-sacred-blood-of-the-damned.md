* PlayOnLinux 4.1.2-dev
    - Tested with Wine 1.4
    - Install path Program Files/GOG.com/Gabriel Knight 3/
    - Shortcuts:
        * Customer Support	["Customer_support.htm" ]
        * Readme	["Readme.txt" ]
        * Manual	["Manual.pdf" ]
        * Gabriel Knight 3 - Blood of the Sacred, Blood of the Damned	["GK3.exe" ]
    - Need a CDROM drive, or ask for "CDROM 1" when started
    - Intro looks ok, ingame 3D is broken
        * http://bugs.winehq.org/show_bug.cgi?id=26566
        * DDrawRendering = gdi forces software rendering
    - According to http://www.sierrahelp.com/Games/GabrielKnight/GK3Help.html GK3.exe accepts -width and -height parameters

GOG installer v2

* PlayOnLinux 4.2.2-dev
    - Tested with Wine 1.4.1
    - Install path GOG Games/Gabriel Knight 3/
    - Shortcuts:
        * Gabriel Knight 3	["GK3.exe" ]
        * Readme	["readme.txt" ]
        * Manual	["Manual.pdf" ]
    - Sort of works with
        * native d3dx9
        * disabled "Incremental rendering"
        * but still very slow, even keeping asyncmouse enabled
