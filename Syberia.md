* PlayOnLinux 4.0.19-dev
    - Tested with Wine 1.5.3
    - Shortcuts:
        - Syberia [Syberia.exe]
        - Manual  [Manual.pdf]
        - Readme  [ReadMe.txt]
    - One logo, then black screen http://bugs.winehq.org/show_bug.cgi?id=21796
    - Improves with Syberia_Collectors_Edition_Crack-MVFS.zip (yet it's supposed to be DRM free!), get introduction video, then a gray screen with version ("SYBERIA VERSION 1.0.0") top right corner in white
    - Fixed by installing vcrun6 package
    - Alternative to running using no-cd patch: start task manager, then double-click to give the focus to the game (!)
        - Used nircmd to simulate that
    - The no-cd crack contains Usp10.dll that is a trojan
    - http://www.gog.com/en/forum/syberia_series/linux_playability talks about videos to rename? Also reported in http://appdb.winehq.org/objectManager.php?sClass=version&iId=19734, "Finally you need to rename few videos. Otherwise the game will ask for a CD and hang when they are needed" - this could be related to the no-cd crack being significantly different from GOG version

instructions:

    $ cd Video
    $ mv ANC10_hansanna.syb c10_hansanna.syb
    $ mv ANC2_hansannab.syb c2_hansannab.syb
    $ mv ANC5_hansanna.syb c5_hansanna.syb 

* PlayOnLinux 4.2.2-dev
    - Tested with Wine 1.4.1
    - Install path Program Files/GOG.com/Syberia/
    - Shortcuts:
        * Manual	["Manual.pdf" ]
        * Readme	["ReadMe.txt" ]
        * Syberia	["Syberia.exe" ]
    - Sound mixing doesn't seem to work, background sounds are too loud
        * Fixed in Wine 1.5.7 it seems

GOG installer v2

* PlayOnLinux 4.2.2-dev
    - Tested with Wine 1.4.1
    - Install path GOG Games/Syberia/
    - Shortcuts:
        * Syberia	["Syberia.exe" ]
        * Readme	["ReadMe.txt" ]
        * Manual	["Manual.pdf" ]
    - No change in black screen issue with either 1.6 or 1.7.4
    - Trick worth trying someday on http://bugs.winehq.org/show_bug.cgi?id=21796
