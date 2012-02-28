Since Incoming and Incoming Forces seem to have separate issues and requirements, it could be 
worth documenting and installing them separately.

* Incoming
    * PlayOnLinux
        * Install ok
        * GPF messagebox at start then runs ok when closed
        * runs in 640x480 only?
        * menus are very fast - game speed is ok
        * visual glitch (no textures) with Wine 1.3.21 (fix between 1.3.30 and 1.3.34)
        * exit with an exitcode != 0 or stay stuck on exit
        * Some slightly looping sounds, not fixed by native dsound (to confirm)
        * Test with 1.4-rc5: lock up at first intro screen!

    * COG10
        * Installs ok, creates shortcuts for
            - Incoming               [Incoming\Incoming.exe]
            - Incoming Manual        [Incoming\Manual.pdf]
            - Incoming Readme        [Incoming\readme.txt]
        * Visual C++ crash, R6034

* Incoming Forces
    * PlayOnLinux
        * no mouse cursor with native dx3d9? (to confirm)
        * visual glitch (skies) with Wine > 1.3.21 (todo: check with current latest, 1.3.36)
        * exit with an exitcode != 0 or stay stuck on exit (latter not confirmed)
        * Some slightly looping sounds, not fixed by native dsound

    * COG10
        * Installs ok, creates shortcuts for
            - Incoming Forces        [Incoming Forces\forces.exe]
            - Incoming Forces Manual [Incoming Forces\Manual.pdf]
            - Incoming Forces Readme [Incoming Forces\asc\language\manuals\English_readme.txt]
        * Visual C++ crash, R6034
