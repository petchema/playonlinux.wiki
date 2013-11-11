* PlayOnLinux
  * Seems mostly ok with 1.3.35 (not played much)
  * Need MouseWrapOverride
  * According to AppDB, set Offscreen rendering = backbuffer

* Shortcuts:
    * Advent Rising [System\advent.exe]
    * Manual [manual.pdf]
    * Readme [Help\ReadMe.int.txt]

GOG Installer v2

* PlayOnLinux 4.2.2-dev
    - Tested with Wine 1.4.1
    - Install path GOG Games/Advent Rising/
    - Shortcuts:
        * Advent Rising	["System/advent.exe" ]
        * Readme	["Help/ReadMe.int.txt" ]
        * Manual	["manual.pdf" ]
    - With Offscreen rendering = backbuffer, crashes after first 3D part (X Error of failed request:  GLXBadContextTag   Major opcode of failed request:  153 (GLX)   Minor opcode of failed request:  5 (X_GLXMakeCurrent))
    - Wine 1.6: slowdowns, sound bubbling
    - But after Advent Revising patch, it needs Offscreen rendering = backbuffer; I should probably investigate settings changes