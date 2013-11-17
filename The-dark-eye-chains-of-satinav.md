GOG installer v2

* PlayOnLinux 4.2.2-dev
    - Tested with Wine 1.5.5
    - Install path GOG Games/The Dark Eye - Chains of Satinav/
    - Shortcuts:
        * The Dark Eye - Chains of Satinav	["satinav.exe" ]
        * Settings	["VisionaireConfigurationTool.exe" ]
    - hmdai tweaks:
        * Unset SDL_AUDIODRIVER before running the game
        * Create C:\tmp in the virtual drive
            - My guess is that it's another environment variable leak - or lack of one
