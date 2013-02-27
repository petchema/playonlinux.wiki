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