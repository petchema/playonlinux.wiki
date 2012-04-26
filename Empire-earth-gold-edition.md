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
