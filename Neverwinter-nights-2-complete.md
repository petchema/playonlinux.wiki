* http://appdb.winehq.org/objectManager.php?sClass=version&iId=17426
* PlayOnLinux 4.2.2-dev
    - Tested with Wine 1.5.27
    - Installer needs /nogui, so starting an install script already
    - Install path GOG Games/Neverwinter Nights 2 Complete/
    - Shortcuts:
        * Neverwinter Nights 2 Complete	["nwn2.exe" ]
        * Multiplayer Key Changer	["SerialTool.exe" ]
        * Manual	["Documentation/Neverwinter Nights 2 - Manual.pdf" ]
        * Manual - Mask of the Betrayer	["Documentation/Neverwinter Nights 2 Mask of the Betrayer - Manual.pdf" ]
        * Walkthrough - Mysteries of Westgate	["Documentation/Neverwinter Nights 2 Mysteries of Westgate - Walkthrough.pdf" ]
        * Manual - Storm of Zehir	["Documentation/Neverwinter Nights 2 Storm of Zehir - Manual.pdf" ]
    - Did not detect 3D video card
        - dxdiag helps go further, but game dereferences a null pointer soon after that
        - Game starts by adding d3dx9
    - http://www.playonlinux.com/en/topic-10009-Neverwinter_Nights_2_GOG_edition.html
