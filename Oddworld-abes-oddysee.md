* PlayOnLinux
    - Tested with 4.0.17-dev
    - Installs ok
    - Sound not in sync with videos, sound drops
    - Tried setting affinity to first CPU, background loop => no change
    - Install d3dx9 and direct draw renderer "gdi" => works! http://appdb.winehq.org/objectManager.php?sClass=version&iId=367
    - d3dx9 no longer needed, only direct draw renderer "gdi" matters
* COG10:
    - Installs ok, creates shortcuts:
        * Abe's Oddysee [AbeWin.exe]
        * Manual        [manual.pdf]
        * Readme        [README.TXT]
* PlayOnLinux 4.2.2-dev
    - Install path Program Files/GOG.com/Abe's Oddysee/
    - Shortcuts:
        * Readme	["README.TXT" ]
        * Manual	["manual.pdf" ]
        * Abe's Oddysee	["AbeWin.exe" ]
    - Wine 1.5.1, 1.5.5, 1.5.12: extremely slow rendering
    - Wine 1.5.10: crash
    - Wine 1.5.13, 1.5.15, 1.5.22, 1.5.27: very good performance

GOG installer v2

* PlayOnLinux 4.2.2-dev
    - Tested with Wine 1.5.15
    - Install path GOG Games/Abe's Oddysee/
    - Shortcuts:
        * Abe's Oddysee	["AbeWin.exe" ]
        * Readme	["README.TXT" ]
        * Manual	["manual.pdf" ]
