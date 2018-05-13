* PlayOnLinux 4.1.8-dev
    - Tested with Wine 1.5.11
    - Install path Program Files/GOG.com/Unreal 2 � The Awakening SE/

Path dump:

    0000000: 5072 6f67 7261 6d20 4669 6c65 732f 474f  Program Files/GO
    0000010: 472e 636f 6d2f 556e 7265 616c 2032 20ef  G.com/Unreal 2 .
    0000020: bfbd 2054 6865 2041 7761 6b65 6e69 6e67  .. The Awakening

* (cont.)
    - Shortcuts:
        * Manual	["Help/Manual.pdf" ]
        * Readme	["Help/Readme.txt" ]
        * Unreal 2 – The Awakening	["gogwrap.exe" GOGUNREAL2]
    - gogwrap.exe start System/Unreal2.exe with affinity on one core and prevents alt-tab
    - Need mouse grab
    - Rename Music/*.con to avoid crash (to be investigated further?)
    - Player moves slowly (armor?) does not feel good
    - TODO: check that the script works if XMP install is selected

GOG installer v2

* PlayOnLinux 4.2.2-dev
    - Tested with Wine 1.4.1
    - Complains about sdbinst.exe
    - Install path GOG Games/Unreal 2 � The Awakening Special Edition/
    - Shortcuts:
        * Unreal 2	["System/Unreal2.exe" ]
        * Readme	["Help/Readme.txt" ]
        * Manual	["Help/Manual.pdf" ]
    - Test with Wine 1.6.1: slight sound bubbling, slowdowns

GOG installer 19575

* PlayOnLinux 4.2.12
    - Major slowdown starting with Wine 3.2 (Wine 3.1 is fine); Tested up to current version (3.8)
