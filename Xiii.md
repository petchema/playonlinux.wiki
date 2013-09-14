* PlayOnLinux
    * Tested with 1.3.37
    * Need full screen mouse grab
    * Seems to work fine, but AppDB mentions "canyon" chapters that are totally unplayable. Investigating ;)
    * Fine 'til Kellownee hideout, then mist and smoke appear badly
    * Fixed by disabling pixel shaders in winecfg (had to backdown to 1.3.36), looking for regressions
    * I think the game would benefit from some AA, but did not find a way to enable it
    * Found the first "canyon" chapter, and indeed everything is black but the sky... No solution so far :((
          - Expected result: http://xiii.opaquit.com/view_savegame.php?savegame=06_06
          - Instead I get: http://ks369561.kimsufi.com/~petchema/gfx/xiii-canyon1.jpg
    * Reported as Bug #30194 http://bugs.winehq.org/show_bug.cgi?id=30194
    * Tested with Wine 1.5.11, nVidia driver 304.37
        - No change
    * Tested with Wine 1.5.14, nvidia driver 304.48
        - No change
* COG10
    * Installs ok, creates shortcuts:
        - XIII    [system\xiii.exe]
        - Manual  [Support\English\Manual.pdf]
        - Readme  [Support\English\Readme.doc]
* PlayOnLinux 4.1.10-dev
    - Tested with Wine 1.5.0
    - Install path GOG Games/XIII/
    - Shortcuts:
        * XIII	["system/XIII.exe" ]
        * Readme	["Readme.doc" ]
        * Manual	["Manual.pdf" ]
    - Tested with Wine 1.4.1, 1.5.8, 1.5.15, 1.5.16, 1.5.20, 1.5.18, 1.5.17
        * 1.5.18 fixes issues with fogs and smokes (easily testable with "05 Kellownee Lake 03.pro" game save http://xiii.opaquit.com/view_savegame.php?savegame=05_03)
* PlayOnLinux 4.2.2-dev
    * Tested with Wine 1.5.29, nvidia driver 313.18
        - no change
    * Tested with Wine 1.6, 1.7.2
        - finally fixed, thank you, thank you, thank you! :)
