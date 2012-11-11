* PlayOnLinux 4.0.20-dev
    - Tested with 1.4-dos_support_0.4
    - Install path Program Files/GOG.com/Dragonsphere/
    - Shortcuts:
        * Answers	["answers.txt" ]
        * Manual	["manual.pdf" ]
        * Graphic mode setup	["Graphic mode setup.exe" GOGDRAGONSPHERE]
        * Dragonsphere	["DOSBOX/DOSBox.exe" -conf dosboxDragonsphere.conf -noconsole -c "exit"]

dosboxDragonsphere.conf:

    [dosbox]
    memsize=30
    [cpu]
    core=dynamic
    cycles=8000
    [autoexec]
    mount C .
    imgmount D "GAME.INST" -t iso
    c:
    cls
    cd DRAGON
    DRAGON.BAT
    exit

GOG Installer v2

* PlayOnLinux 4.1.9-dev
    - Tested with With 1.4-dos_support_0.6
    - Install path GOG Games/Dragonsphere/
    - Shortcuts:
        * Dragonsphere	["DOSBOX/DOSBox.exe" -conf "C:\GOG Games\Dragonsphere\dosboxDragonsphere.conf" -conf "C:\GOG Games\Dragonsphere\dosboxDragonsphere_single.conf" -noconsole -c exit]
        * Graphic Mode Setup	["DOSBOX/GOGDOSConfig.exe" GOGDRAGONSPHERE]
        * Manual	["manual.pdf" ]
        * Answers	["answers.txt" ]
