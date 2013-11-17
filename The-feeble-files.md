* PlayOnLinux
    * Installs ok, but need some tweaking since manual install is not able to
      create shortcuts with arguments.

        ScummVM used; Switching to native version need changing all paths in .ini
        file

* COG10
    * Installs ok (ScummVM!), creates shortcuts for
        - The Feeble Files [ScummVM\scummvm.exe -c "C:\...\feeble.ini"]
        - Manual [Manual.pdf]

feeble.ini:

    [feeble]
    description=The Feeble Files
    path=C:\Program Files\GOG.com\The Feeble Files\
    platform=windows
    gameid=feeble
    language=en
    savepath=C:\Program Files\GOG.com\The Feeble Files\

GOG installer v2

* PlayOnLinux 4.2.2-dev
    - Tested with 1.4-scummvm_support
    - Install path GOG Games/The Feeble Files/
    - Shortcuts:
        * The Feeble Files	["ScummVM/scummvm.exe" -c "C:\GOG Games\The Feeble Files\feeble.ini" feeble]
        * Manual	["manual.pdf" ]

feeble.ini:

    [feeble]
    description=The Feeble Files
    path=C:\GOG Games\The Feeble Files
    platform=windows
    gameid=feeble
    language=en
    savepath=C:\GOG Games\The Feeble Files
