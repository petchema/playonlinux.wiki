(DOSBox)
* PlayOnLinux 4.2.2-dev
    - Tested with 1.4-dos_support_0.6
    - Install path GOG Games/Catacombs Pack/
    - Shortcuts:
        * Catacombs Pack	["DOSBOX/DOSBox.exe" -conf "..\dosbox_Catacomb.conf" -conf "..\dosbox_Catacomb_single.conf" -noconsole -c exit]
        * Graphic Mode Setup	["DOSBOX/GOGDOSConfig.exe" GOGCATACOMBSPACK]
        * Readme [The Catacomb]	["Catacomb/readme.txt" ]
        * Readme [Catacomb 3D]	["Cat3D/readme.txt" ]
        * Readme [Catacomb Abyss]	["Abyss/readme.txt" ]
        * Readme [Catacomb Armageddon]	["Armageddon/readme.txt" ]
        * Readme [Catacomb Apocalypse]	["Apocalypse/readme.txt" ]

dosbox_Catacomb.conf:

    [dosbox]
    memsize=16
    [cpu]
    core=auto
    cycles=auto
    [mixer]
    rate=22050
    blocksize=2048
    prebuffer=120
    [sblaster]
    sbtype=sb16
    sbbase=220
    irq=7
    dma=1
    hdma=5
    oplmode=auto
    oplrate=22050
    [gus]
    gus=false
    [ipx]
    ipx=false

dosbox_Catacomb_single.conf:

    [autoexec]
    @echo off
    cls
    @ECHO ESC[40;1m
    @ECHO  ----------------------------
    @ECHO  Catacombs Pack
    @ECHO  ----------------------------
    @ECHO on
    @ECHO off
    @ECHO  1) The Catacomb
    @ECHO  2) Catacomb 3D: Descent
    @ECHO  3) Catacomb Abyss
    @ECHO  4) Catacomb Armageddon
    @ECHO  5) Catacomb Apocalypse
    @ECHO on
    @ECHO off
    @ECHO  ----------------------------
    @ECHO  6) exit program             
    @ECHO  ----------------------------
    @ECHO ESC[0m
    @ECHO on 
    @ECHO off
    @choice /c123456 /s Which game do you want to run? [1-6]: /n 
    if errorlevel 6 goto exit
    if errorlevel 5 goto apocalypse
    if errorlevel 4 goto armageddon
    if errorlevel 3 goto abyss
    if errorlevel 2 goto 3D
    if errorlevel 1 goto catacomb
    
    :catacomb
    @echo off
    mount C "..\Catacomb"
    c:
    cls
    catacomb
    exit
    
    :3D
    @echo off
    mount C "..\Cat3D"
    c:
    cls
    cat3d
    exit
    
    :abyss
    @echo off
    mount C "..\Abyss"
    c:
    cls
    catabyss
    exit
    
    :armageddon
    @echo off
    mount C "..\Armageddon"
    c:
    cls
    catarm
    exit
    
    :apocalypse
    @echo off
    mount C "..\Apocalypse"
    c:
    cls
    catapoc
    exit
    
    :exit
    exit
