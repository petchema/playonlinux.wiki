* PlayOnLinux 4.1.10-dev
    - Tested with Wine 1.5.24
    - Install path Program Files/GOG.com/Runaway - A Twist Of Fate/
    - Shortcuts:
        * Config	["RATOF-Config.exe" ]
        * Manual	["manual.pdf" ]
        * Runaway - A Twist Of Fate	["RATOF.exe" ]
    - "The screen adapter for running Runaway: A Twist of Fate was not set up.", and none to select from in the configuration tool
        * http://forum.runaway-thegame.com/viewtopic.php?p=25908 => Runaway3_window_mode.zip
        * didn't work well for me
        * nor did the more recent version from http://sourceforge.net/p/dxwnd/home/Home/
        * Could launch the game by faking config tool work:

ratof.config:

    Adapter = 0
    Width = 1280
    Height = 1024
    Format = 0
    RefreshRate = 60
