* AppDB
    - Incubation rated Platinum under 1.3.26 http://appdb.winehq.org/objectManager.php?sClass=version&iId=24240
* PlayOnLinux
    - Tested with 1.5.2
    * Incubation
        - No sound during introduction
        - According to http://appdb.winehq.org/objectManager.php?sClass=version&iId=24240 there must be a CD Audio in drive (real or emulated) to get sound in cutscenes. Tried with one in real drive to no effect.
    - Tested with 1.4-rc1
    * Battle Isle 3
        - "CDROM not in drive, please insert first CD"
    * Incubation
        - No sound during introduction
        - Aborted introduction, now just GPF's
    - Tested with 1.3.27-rawinput2
    * Incubation
        - No sound during introduction
        - unimplemented function msvcp90.dll.??0?$basic_ostringstream@DU?$char_traits@D@std@@V?$allocator@D@2@@std@@QAE@H@Z

* COG10
    * Installs ok, creates tons of shorcuts: http://ks369561.kimsufi.com/~petchema/gfx/Battle%20Isle%20Platinum%20menus.jpg
        - Battle Isle                                   [cd BI1 && dosbox.exe -conf dosboxBI1.conf -noconsole -c "exit"]
        - Battle Isle - Graphic mode setup              [Graphic mode setup.exe GOGBATTLEISLE1]
        - Battle Isle - Background                      [BI1\Background.pdf]
        - Battle Isle - Manual                          [BI1\Manual.pdf]
        - Battle Isle - Quick Ref Card                  [BI1\Quick_Ref_Card.pdf]
        - Battle Isle 2                                 [cd BI2 && dosbox.exe -conf dosboxBI2.conf -noconsole -c "exit"]
        - Battle Isle 2 - Graphic mode setup            [Graphic mode setup.exe GOGBATTLEISLE2]
        - Battle Isle 2 - Manual                        [BI2\Manual.pdf]
        - Battle Isle 2 Scenery                         [cd BI2_SCEN && dosbox.exe -conf dosboxBI2SC.conf -noconsole -c "exit"]
        - Battle Isle 2 Scenery - Graphic mode setup    [Graphic mode setup.exe GOGBATTLEISLE2SC]
        - Battle Isle 2 Scenery - Manual                [BI2_SCEN\Manual.pdf]
        - Battle Isle 3                                 [BI3\SDI\SDI_1R.EXE]
        - Battle Isle 3 - Manual                        [BI3\Manual.pdf]
        - Battle Isle 3 - Reference Card                [BI3\Reference_Card.pdf]
        - Battle Isle: The Desert                       [cd BI1D1 && dosbox.exe -conf dosboxBI1D1.conf -noconsole -c "exit"]
        - Battle Isle: The Desert - Graphic mode setup  [Graphic mode setup.exe GOGBATTLEISLE1D1]
        - Battle Isle: The Moon                         [cd BI1D2 && dosbox.exe -conf dosboxBI1D2.conf -noconsole -c "exit"]
        - Battle Isle: The Moon - Graphic mode setup    [Graphic mode setup.exe GOGBATTLEISLE1D2]
        - Historyline 1914-1918                         [cd BI1HL && dosbox.exe -conf dosboxBI1HL.conf -noconsole -c "exit"]
        - Historyline 1914-1918 - Graphic mode setup    [Graphic mode setup.exe GOGBATTLEISLE1HL]
        - Historyline 1914-1918 - Manual                [BI1HL\manual.pdf]
        - Incubation                                    [Incubation\Launcher.exe -english -directx]
        - Incubation - Editor                           [Incubation\Editor.exe GOGBATTLEISLE3INCUBATION] ?
        - Incubation - Manual                           [Incubation\Manual.pdf]
        - Incubation: The Wilderness Missions           [Incubation\Launcher.exe -addon]
        - Incubation: The Wilderness Missions - Manual  [Incubation\WM_Manual.pdf]
    * Battle Isle 3
        - "could not detect amount of memory"
        - Lots of "MCI" errors, prevents the game from working
        - Game window does not maximize properly, have to deselect then reselect "Maximize". Maybe just a side-effect of error dialog boxen mentionned above showing up
    * Incubation
        - No sound in introduction?
        - No music?
    * Incubation, the Wilderness Missions
        - No music?
    * Editor
        - Weird colors, gfx half width (problem with my 32bit depth?)