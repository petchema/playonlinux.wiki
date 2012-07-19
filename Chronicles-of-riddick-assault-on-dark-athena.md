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
            - users/$LOGIN/Local Settings/Application Data/Atari/The Chronicles of Riddick - Assault on Dark Athena/Environment.cfg: VID_PIXELASPECT=1.000000
        * Could be just my computer (multiscreen?)