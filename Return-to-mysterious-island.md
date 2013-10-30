* PlayOnLinux 4.1.9-dev
    - Tested with Wine 1.5.20
    - Install path Program Files/GOG.com/Return to Mysterious Island/
    - Shortcuts:
        * Readme	["[EN] ReadMe.txt" ]
        * Manual	["RTMI_Manual_EN.pdf" ]
        * Language Setup	["Language.exe" ]
        * Return to Mysterious Island	["RtMI.exe" ]
    - Returns control immediately with an exitcode != 0, but the game goes on
    - Interface elements disappear immediately
        * Workaround is to disable hardware acceleration

Users/Profile1/config.ini: 

    [OPTION]
    bUseHardware=0
    bUse32=0

config.ini:

    [OPTION]
    bUseHardware=0
    bUse32BitsSprites=0
    bUse32BitsScreen=0

GOG installer v2

* PlayOnLinux 4.2.2-dev
    - Tested with Wine 1.4.1
    - Install path GOG Games/Return to Mysterious Island/
    - Shortcuts:
        * Return to Mysterious Island	["RtMI.exe" ]
        * Readme	["[EN] ReadMe.txt" ]
        * Manual	["RTMI_Manual_EN.pdf" ]
        * Language Setup	["Language.exe" ]
