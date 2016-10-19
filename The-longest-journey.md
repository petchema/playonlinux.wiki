* More infos in https://github.com/wine-compholio/wine-staging/issues/232
* PlayOnLinux
    * Tested with 1.3.37, 1.4-rc1, 1.5.4
    * Install path Program Files/GOG.com/The Longest Journey/
    * Shortcuts:
        * Readme	["readme.txt" ]
        * Manual	["manual.pdf" ]
        * The Longest Journey	["Game.exe" ]
    * Characters are not drawn
        * http://bugs.winehq.org/show_bug.cgi?id=11819
        * Set of patches for 1.3.32 to make it work (almost perfectly) http://appdb.winehq.org/objectManager.php?sClass=version&iId=8015 "Playable with wine 1.3.32 + patches"
    * GPF on exit

GOG installer v2

* PlayOnLinux 4.2.2-dev
    - Tested with Wine 1.3.32-tlj
    - Install path GOG Games/The Longest Journey/
    - Shortcuts:
        * The Longest Journey	["game.exe" ]
    - "game: RootPath Registry information missing!"

* Supposed to be fixed in Wine 1.9.21 https://bugs.winehq.org/show_bug.cgi?id=11819
