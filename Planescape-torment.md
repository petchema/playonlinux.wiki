* PlayOnLinux 4.1.2-dev
    - Tested with Wine 1.5.3
    - Install path Program Files/GOG.com/Planescape Torment/
    - Shortcuts:
        * Manual	["manual.pdf" ]
        * Readme	["Readme.txt" ]
        * Planescape Torment	["Torment.exe" ]
   - Compatible with Widescreen mod script
   - Could also be worth considering: http://www.gog.com/en/news/mod_spotlight_planescape_torment_mods_guide/

GOG Installer v2

* PlayOnLinux 4.1.9-dev
    - Tested with With 1.4.1
    - Install path GOG Games/Planescape Torment/
    - Shortcuts:
        * Planescape Torment	["Torment.exe" ]
        * Readme	["Readme.txt" ]
        * Manual	["manual.pdf" ]
    - "An assertion failed in F:\Torment\Source\chitin\Chitin.cpp at line number 1393 - Programmer says: Error initializing key table, bad key file"
        * They're 2 Torment.exe because GOG used WeiDU, and POL_Shortcut picks the wrong one
    - Mouse cursor trails
        * Again because of WeiDU patch already installed
    - Fix is to uninstall then remove WeiDU
        * Fixes compatibility issue with widescreen install script too
