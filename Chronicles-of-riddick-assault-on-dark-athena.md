* PlayOnLinux 4.1.4-dev
    - Tested with Wine 1.5.5
    - Install path Program Files/GOG.com/The Chronicles of Riddick - Assault on Dark Athena/
    - Shortcuts:
        * Manual	["RIDDICK_PC_MANUAL_GB.pdf" ]
        * Manual [French]	["RIDDICK_PC_MANUAL_FR.pdf" ]
        * Manual [Spanish]	["RIDDICK_PC_MANUAL_ES.pdf" ]
        * Manual [German]	["RIDDICK_PC_MANUAL_DE.pdf" ]
        * Manual [Italian]	["RIDDICK_PC_MANUAL_IT.pdf" ]
        * Language Setup	["DarkAthena_Launcher.exe" ]
        * The Chronicles of Riddick - Assault on Dark Athena	["System/Win32_x86/DarkAthena.exe" ]
    - The mouse doesn't seem to work
        * Fixed by rawinput patch
    - Performance is terrible
    - Display ratio issue, videos at the beginning are more like squares than 4:3, and then the game has the same issue
        * pixel aspect=auto -> pixel aspect=normal in settings?
            - Program Files/GOG.com/The Chronicles of Riddick - Assault on Dark Athena/Environment.cfg:VID_PIXELASPECT=-1.000000
        * Could be just my computer (multiscreen?)

GOG Installer v2

* PlayOnLinux 4.1.9-dev
    - Tested with With 1.5.9-raw3
    - Installer crashes
        * Default interface leaks some resource, need to use /nogui parameter to work around it
    - Install path GOG Games/The Chronicles of Riddick - Assault on Dark Athena/
    - Shortcuts:
        * The Chronicles of Riddick - Assault on Dark Athena	["GOG Games/The Chronicles of Riddick - Assault on Dark Athena/System/Win32_x86/DarkAthena.exe" ]
        * Manual	["GOG Games/The Chronicles of Riddick - Assault on Dark Athena/RIDDICK_PC_MANUAL_GB.pdf" ]
        * Manual [French]	["GOG Games/The Chronicles of Riddick - Assault on Dark Athena/RIDDICK_PC_MANUAL_FR.pdf" ]
        * Manual [Spanish]	["GOG Games/The Chronicles of Riddick - Assault on Dark Athena/RIDDICK_PC_MANUAL_ES.pdf" ]
        * Manual [German]	["GOG Games/The Chronicles of Riddick - Assault on Dark Athena/RIDDICK_PC_MANUAL_DE.pdf" ]
        * Manual [Italian]	["GOG Games/The Chronicles of Riddick - Assault on Dark Athena/RIDDICK_PC_MANUAL_IT.pdf" ]

