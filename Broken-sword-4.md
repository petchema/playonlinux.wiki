* PlayOnLinux 4.0.19-dev
    - Tested with Wine 1.5.3
    - Crashes upon start
    - http://bugs.winehq.org/show_bug.cgi?id=19503
    - http://bugs.winehq.org/show_bug.cgi?id=12966
    - http://bugs.winehq.org/show_bug.cgi?id=12966#c20: The crash seems to be due to wined3d trying to access an already freed surface (see d3d log). It's probably similar to the refcount issue with bug 10758. http://bugs.winehq.org/show_bug.cgi?id=10758
* PlayOnLinux 4.1.3-dev
    - Tested with Wine 1.5.7
    - "Movie projector effect"
    - Install dxfullsetup

* COG10:
    * Installs ok, creates shortcuts:
        - Broken Sword - The Angel of Death [bs4pc.exe]
        - Manual                            [Manual.pdf]