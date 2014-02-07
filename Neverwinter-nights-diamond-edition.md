* There's a native Linux client, but there's so many different installation instructions, I'm lost:
    - http://social.bioware.com/forum/1/topic/187/index/4643217

* GOG version is actually version 169

* PlayOnLinux
    - Tested with Wine 1.5.0, 1.4, 1.3.34, 1.3.30, 1.3.28:
        - After the introduction videos, I get a black screen with just a (hand) mouse pointer

    - Tested with 1.3.23, 1.3.26, 1.3.27:
        - After the introduction videos, I get the logo, and when clicking on it the menu appears

    - Known issue it seems: http://bugs.winehq.org/show_bug.cgi?id=28869

* COG10:
    - Installs ok, creates shortcuts:
        * Neverwinter Nights Diamond Edition [nwn.exe]
        * Manual                             [NWN_OnlineManual.pdf]
        * Manual (Hordes of the Underdark)   [NWNHordes_Manual.pdf]
        * Manual (Shadows of Undrentide)     [NWN_SoU_OnlineManual.pdf]
        * Readme                             [readme.txt]
        * Readme (Hordes of the Underdark)   [HotUreadme.txt]
        * Readme (Shadows of Undrentide)     [SoUreadme.txt]
    - Seems to work just fine, videos, game,...

GOG Installer v2

* PlayOnLinux 4.1.9-dev
    - Tested with With 1.3.27
    - Installer crashes
        * Default interface leaks some resource, need to use /nogui parameter to work around it
    - Install path GOG Games/Neverwinter Nights Diamond Edition/
    - Shortcuts:
        * Neverwinter Nights Diamond Edition	["nwmain.exe" ]
        * Readme	["readme.txt" ]
        * Manual	["NWN_OnlineManual.pdf" ]
        * Manual (Hordes of the Underdark)	["NWNHordes_Manual.pdf" ]
        * Manual (Shadows of Undrentide)	["NWN_SoU_OnlineManual.pdf" ]
        * Neverwinter Nights (Safe Mode)	["nwmain.exe" +TestNewModule "xyz"]
        * Settings	["nwconfig.exe" ]
        * NWN Toolset	["nwtoolset.exe" ]
* PlayOnLinux 4.2.2-dev
    - Tested up to 1.7.6, black screen after videos
    - Fixed in 1.7.12, according to changelog and own tests
