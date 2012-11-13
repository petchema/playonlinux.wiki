Work ok (dosbox!)

* Starflight 1 backup/restore involves command-line, whose access has been denied by GoG setup; 
  The simplest way to give back the very important backup feature is to remove the "exit" commands from
  .ini file, shortcut command line, and registry command line

* PC Speaker sound show that native DosBox gives more accurate timing that Wine DosBox

GOG Installer v2

* PlayOnLinux 4.1.9-dev
    - Tested with With 1.4-dos_support_0.6
    - Install path GOG Games/Starflight 1 and 2/
    - Shortcuts:
        * Starflight 1	["DOSBOX/DOSBox.exe" -conf "C:\GOG Games\Starflight 1 and 2\Starflight 1\dosboxSF1.conf" -conf "C:\GOG Games\Starflight 1 and 2\Starflight 1\dosboxSF1_single.conf" -noconsole -c exit]
        * Graphic Mode Setup	["DOSBOX/GOGDOSConfig.exe" GOGSTARFLIGHT1]
        * Manual	["Starflight 1/manual.pdf" ]
        * Map	["Starflight 1/map.pdf" ]
        * Reset and Start the Game	["DOSBOX/DOSBox.exe" -conf "C:\GOG Games\Starflight 1 and 2\Starflight 1\dosboxSF1.conf" -conf "C:\GOG Games\Starflight 1 and 2\Starflight 1\dosboxSF1_setup.conf" -noconsole -c exit]
        * Starflight starcodes	["Starflight 1/Starflight_codes_by_gog.exe" ]
        * Starflight 2	["DOSBOX/DOSBox.exe" -conf "C:\GOG Games\Starflight 1 and 2\Starflight 2\dosboxSF2.conf" -conf "C:\GOG Games\Starflight 1 and 2\Starflight 2\dosboxSF2_single.conf" -noconsole -c exit]
        * Graphic Mode Setup	["DOSBOX/GOGDOSConfig.exe" GOGSTARFLIGHT2]
        * Manual	["Starflight 2/manual.pdf" ]
        * Map	["Starflight 2/map.pdf" ]
