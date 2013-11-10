* PlayOnLinux
    - Tested with PlayOnLinux 4.0.17-dev
    - Tested with Wine 1.5.0
    - Works ok, created a script with native ScummVM (optional)

* COG10:
    - Installs ok, creates shortcuts:
        * Simon the Sorcerer [ScummVM\scummvm.exe -c "C:\Program Files\GOG.com\Simon the Sorcerer\simon1.ini" simon1]
        * Manual             [manual.pdf]
        * Walkthrough        [walkthrough.doc]

simon1.ini:

    [simon1]
    description=Simon the Sorcerer 1 (CD/Windows/English)
    path=C:\Program Files\GOG.com\Simon the Sorcerer\
    platform=windows
    gameid=simon1
    language=en
    savepath=C:\Program Files\GOG.com\Simon the Sorcerer\

GOG installer v2

* PlayOnLinux 4.2.2-dev
    - Tested with 1.4-scummvm_support
    - Install path GOG Games/Simon the Sorcerer/
    - Shortcuts:
        * Simon the Sorcerer	["ScummVM/scummvm.exe" -c "C:\GOG Games\Simon the Sorcerer\simon1.ini" simon1]
        * Manual	["manual.pdf" ]
        * Walkthrough	["walkthrough.doc" ]
        * Simon the Sorcerer (subtitles)	["ScummVM/scummvm.exe" -c "C:\GOG Games\Simon the Sorcerer\DOS\simon1.ini" simon1]

simon1.ini:

    [simon1]
    description=Simon the Sorcerer 1 (CD/Windows/English)
    path=C:\GOG Games\Simon the Sorcerer\
    platform=windows
    gameid=simon1
    language=en
    savepath=C:\GOG Games\Simon the Sorcerer\

