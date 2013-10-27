* PlayOnLinux
    * Script exists for "Age of Wonders" (no specific version), but fails for GoG install
      (shortcut to wrong directory)

    - Install path Program Files/GOG.com/Age of Wonders Shadow Magic/
    - Shortcuts:
        * Quickplay Guide	["QuickStart.pdf" ]
        * Readme	["Readme.html" ]
        * Config	["AoWSMSetup.exe" ]
        * Editor	["AoWSMEd.exe" ]
        * Age of Wonders - Shadow Magic	["Launcher.exe" AoWSMCompat]
    * Running AoWSM.exe: 
        * need virtual desktop (biscreen); Or "window" in setup, even better
        * sluggish responses
        *  according to WineHQ: Cursor: color; Direct3D: no

           * improves cursor tramatically, game still lags

        * "Verrouillage du mode cible de rendu = readtex" helps somewhat
    * Running Launcher.exe AoWSMCompat works

* COG10
    * Installs ok, but shortcut created (with GoG tweaks) doesn't work; 

    * Also creates link to: Config (AoWSMSetup.exe), Editor (AoWSMEd.exe),
      Quickplay Guide (QuickStart.pdf), Readme (Readme.html)

    * Running AoWSM.exe starts the ok (video), then lots of stability problems

    * Cursor: colors helps a lot

* **renice wineserver!!**

GOG installer v2

* PlayOnLinux 4.2.2-dev
    - Tested with Wine 1.4.1
    - Install path GOG Games/Age of Wonders - Shadow Magic/
    - Shortcuts:
        * Age of Wonders - Shadow Magic	["Launcher.exe" AoWSMCompat]
        * Readme	["Readme.html" ]
        * Quickplay Guide	["QuickStart.pdf" ]
        * Settings	["AoWSMSetup.exe" ]
        * Editor	["AoWSMEd.exe" ]
