* PlayOnLinux 4.0.19-dev
    - Tested with Wine 1.5.3
    - Crashes upon start
    - http://bugs.winehq.org/show_bug.cgi?id=19503
    - http://bugs.winehq.org/show_bug.cgi?id=12966
    - http://bugs.winehq.org/show_bug.cgi?id=12966#c20: The crash seems to be due to wined3d trying to access an already freed surface (see d3d log). It's probably similar to the refcount issue with bug 10758. http://bugs.winehq.org/show_bug.cgi?id=10758
* PlayOnLinux 4.1.3-dev
    - Tested with Wine 1.5.7
    - Install path Program Files/GOG.com/Broken Sword - The Angel of Death/
    - Shortcuts:
        * Manual	["manual.pdf" ]
        * Broken Sword - The Angel of Death	["bs4pc.exe" ]
    - "Movie projector effect"
        - Install dxfullsetup => fixed (actually only d3dx9_36.dll needed? http://appdb.winehq.org/objectManager.php?sClass=version&iId=12655&iTestingId=72355)

* COG10:
    * Installs ok, creates shortcuts:
        - Broken Sword - The Angel of Death [bs4pc.exe]
        - Manual                            [Manual.pdf]

GOG Installer v2

* PlayOnLinux 4.1.9-dev
    - Tested with With 1.5.7
    - Install path GOG Games/Broken Sword - The Angel of Death/
    - Shortcuts:
        * Broken Sword - The Angel of Death	["bs4pc.exe" -language=english]
        * Manual	["manual.pdf" ]
* PlayOnLinux 4.2.3-dev
    - Wine 1.5.15, 1.5.22: fast
    - Wine 1.5.23, 1.5.24, 1.5.25, 1.5.27, 1.5.31, 1.6, 1.6.2, 1.7.11: slow