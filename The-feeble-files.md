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
