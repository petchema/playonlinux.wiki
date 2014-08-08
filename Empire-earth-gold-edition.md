* PlayOnLinux

    * Manage to start with d3dx9, directmusic, vcrun6
    * Very slow/erratic mouse, mouse pointer leaving garbage http://bugs.winehq.org/show_bug.cgi?id=13351
    * X server crashes! :( (not detected at first...weird)

* COG10

    * Installs ok, creates shortcuts for
        - Empire Earth           [ .../Empire Earth/Empire Earth.exe ]
        - Empire Earth - The Art of Conquest [ .../Empire Earth - The Art of Conquest/EE-AOC.exe ]
        - Manual                 [ .../Empire Earth/Manual.pdf ]
        - Manual (addon)         [ .../Empire Earth - The Art of Conquest/manual_aoc.pdf ]
        - Readme                 [ .../Empire Earth - The Art of Conquest/Readme.txt ]
        - Scenario Editor Manual [ .../Empire Earth/scenario_editor_manual.pdf ]
        - Technology Tree        [ .../Empire Earth/technology_tree.pdf ]
        - Technology Tree (addon) [ .../Empire Earth - The Art of Conquest/technology_tree_aoc.pdf ]

    Need Visual C++ 6.0 support
    then fail, will have to go read forums :p

    Disable DirectMusic

        REGEDIT4

        [HKEY_CURRENT_USER\Software\SSSI\Empire Earth]
        "Music Enabled"=dword:00000000
    Need to capture mouse

GOG Installer v2

* PlayOnLinux 4.2.5-dev
    - Tested with Wine 1.6.2
    - Install path GOG Games/Empire Earth Gold Edition/
    - Shortcuts:
        * Empire Earth  ["Empire Earth/Empire Earth.exe" ]
        * Readme        ["Empire Earth/readme.txt" ]
        * Manual        ["Empire Earth/Manual.pdf" ]
        * Scenario Editor Manual        ["Empire Earth/scenario_editor_manual.pdf" ]
        * Technology Tree       ["Empire Earth/technology_tree.pdf" ]
        * Empire Earth - The Art of Conquest    ["Empire Earth - The Art of Conquest/EE-AOC.exe" ]
        * Readme        ["Empire Earth - The Art of Conquest/readme.txt" ]
        * Manual        ["Empire Earth - The Art of Conquest/manual_aoc.pdf" ]
        * Technology Tree (addon)       ["Empire Earth - The Art of Conquest/technology_tree_aoc.pdf" ]
    - slow mouse pointer
        * XInput Linear Profile works!
    - Some mouse trails
        * Wine 1.6.2: mouse trails
        * Wine 1.7.0, 1.7.7, 1.7.8: fixed
        * (So it's not exactly like Lionheart: Legacy of the Crusader)