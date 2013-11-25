* PlayOnLinux 4.0.19-dev
    - Tested with Wine 1.5.2
    - Installs, asks for Windows Media Player 6.4
         - This is wmpcdcs8.exe that fails installing. Installing WMP 6.4 (setting temporarily OS as win98) before doesn't help
    - I suspect some sounds are missing (slamming of car trunk, tires screeching, foot steps,...). Related to above problem?
* PlayOnLinux 4.1.4-dev
    - Tested with Wine 1.5.8
    - No change

* PlayOnLinux 4.1.9-dev
    - Tested with Wine 1.5.15
    - Installed dsound, sounds are there! Faint, but there (on purpose? Maybe that's just me expecting stronger sounds from the beginning)
    - No native dsound, missing sounds again, so it's necessary in the end.
    - Crashes during first run, then later runs fine. Need to find out what's set during this first run
        - C:\windows\RUNAWAY.INI

    [GUIDS]
    VIDEO={aeb2cdd4,6e41,43ea,94,1c,83,61,cc,76,7,81}

* COG10:
    - Installs, asks for Windows Media Player 6.4
    - Creates shortcuts:
        * Runaway - A Road Adventure [Runaway.exe]
        * Manual                     [manual.pdf]
        * Readme                     [README.TXT]
    - Wrong colors (flashy pink and green), 2x too narrow (32/16 depth bug?)
    - crashes when losing focus

GOG installer v2

* PlayOnLinux 4.2.2-dev
    - Tested with Wine 1.4.1
    - Install path GOG Games/Runaway - A Road Adventure/
    - Shortcuts:
        * Runaway - A Road Adventure	["Runaway.exe" ]
        * Readme	["README.TXT" ]
        * Manual	["manual.pdf" ]
    - Tested with Wine 1.6.1: same missing sounds without dsound component