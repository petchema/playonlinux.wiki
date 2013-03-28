* PlayOnLinux 4.1.10-dev
    - Tested with Wine 1.5.24
    - Install path Program Files/GOG.com/Zork Grand Inquisitor/
    - Shortcuts:
        * Manual	["manual.pdf" ]
        * Readme	["README.rtf" ]
        * Customer Support	["Customer_support.htm" ]
        * Zork Grand Inquisitor	["zpeed.exe" ]
    - zpeed.exe is an AutoHotkey wrapper that seems to apply some mouse pointer clipping and set PanaRotateSpeed=0 in Inquis.ini
    - does not seem to work right under Wine, you get the clipping but not the app
    - running zgiwin.exe directly crashes right away
        * Setting virtual desktop to 640x480 as suggested on the AppDB didn't help
        * Using Xephyr doesn't work as the game looks for OpenGL
* PlayOnLinux 4.2.1-dev
    - Tested with Wine 1.5.26
    - Install path GOG Games/Zork Grand Inquisitor/
    - Shortcuts:
        * Zork Grand Inquisitor	["Zengine.exe" -f]
        * Readme	["README.rtf" ]
        * Manual	["manual.pdf" ]
    - wine: Unhandled page fault on read access to 0x7db12ee5 at address 0x7db12ee5 (thread 002b) at end of installation
        * Not reproduced...
    - Some sound bubbleing, but otherwise runs fine (finally!)
    - zEngine can be compiled natively https://github.com/Marisa-Chan/Zengine

