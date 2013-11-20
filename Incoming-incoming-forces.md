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
        * Test with 1.2.3: immediate crash
        * Test with 1.3.6: black screen, gray patch in place of logo then immediately back to desktop
        * Test with 1.3.23, 1.3.26, 1.3.28, 1.3.30: black screen, gray patch in place of the logo
        * Test with 1.3.34: black screen
        * Test with 1.3.35, 1.3.36, 1.3.37, 1.4-rc3, 1.4-rc4, 1.4-rc5: lock up at first intro screen!

        wine: Call from 0x7b83b352 to unimplemented function  msvcp90.dll.??0?$basic_ostringstream@DU?$char_traits@D@std@@V?$allocator@D@2@@std@@QAE@H@Z, aborting
        wine: Unimplemented function msvcp90.dll.??0?$basic_ostringstream@DU?$char_traits@D@std@@V?$allocator@D@2@@std@@QAE@H@Z called at address 0x7b83b352 (thread 0023), starting debugger...
        err:seh:raise_exception Unhandled exception code c0000005 flags 0 addr 0x7e07cea3

        * Need vcrun2008
        * Does not exit with 0 exitcode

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

GOG Installer v2

* PlayOnLinux 4.2.2-dev
    - Tested with Wine 1.4.1
    - Install path GOG Games/Incoming and Incoming Forces/
    - Shortcuts:
        * Incoming	["Incoming/incoming.exe" ]
        * Readme	["Incoming/readme.txt" ]
        * Manual	["Incoming/Manual.pdf" ]
        * Incoming Forces	["Incoming Forces/forces.exe" ]
        * Readme	["Incoming Forces/asc/language/manuals/English_readme.txt" ]
        * Manual	["Incoming Forces/Manual.pdf" ]
