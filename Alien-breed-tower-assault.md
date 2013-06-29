(DOSBox)
* PlayOnLinux 4.1.7-dev
    - Tested with 1.4-dos_support_0.5
    - Install path Program Files/GOG.com/Alien Breed Pack/
    - Shortcuts:
        * Manual	["Alien Breed Tower Assault/manual.pdf" ]
        * Graphic mode setup	["Graphic mode setup.exe" GOGALIENBREEDTA]
        * Alien Breed Tower Assault	["DOSBOX/dosbox.exe" -conf dosboxABTA.conf -noconsole -c "exit"]
        * Config	["DOSBOX/dosbox.exe" -conf dosboxAB_setup.conf]
        * Key Bindings	["Alien Breed/keybindings.txt" ]
        * Manual	["Alien Breed/manual.pdf" ]
        * Graphic mode setup	["Graphic mode setup.exe" GOGALIENBREED]
        * Alien Breed	["DOSBOX/dosbox.exe" -conf dosboxAB.conf -noconsole -c "exit"]
    - GOGALIENBREED started from Program Files/GOG.com/Alien Breed Pack/Alien Breed/
        * (ALIEN.EXE, CONFIG.EXE)
    - GOGALIENBREEDTA started from Program Files/GOG.com/Alien Breed Pack/Alien Breed Tower Assault/
        * (TA.EXE)
    - Get "Exit to error: DMA segbound wrapping (read)" crash after Tower Assault introduction
        * GOG uses DOSBox 0.73 that doesn't seem to have this problem (http://vogons.zetafleet.com/viewtopic.php?t=25008)

dosboxAB.conf:

    [sdl]
    fulldouble=true
    [dosbox]
    machine=vesa_oldvbe
    [cpu]
    core=auto
    cputype=486_slow
    cycles=3000
    [sblaster]
    type=sb16
    base=220
    irq=7
    dma=1
    hdma=5
    mixer=true
    oplmode=auto
    oplrate=22050
    [IPX]
    Enable=1
    Connection=1
    ipx=true
    [autoexec]
    mount C .
    c:
    cls
    @echo off
    c:
    Alien.exe
    exit

dosboxAB_setup.conf:

    same, but
    [autoexec]
    mount C .
    c:
    cls
    @echo off
    c:
    config
    exit

dosboxABTA.conf:

    same, but
    [sblaster]
    type=sb1
    base=220
    irq=5
    dma=1
    hdma=5
    mixer=true
    oplmode=auto
    oplrate=22050
    [autoexec]
    mount C .
    c:
    cls
    @echo off
    c:
    TA.exe
    exit

GOG Installer v2

* PlayOnLinux 4.2.2-dev
    - Tested with 1.4-dos_support_0.64
    - Complains about sdbinst.exe
    - Install path GOG Games/Alien Breed Pack/
    - Shortcuts:
        * Alien Breed	["DOSBOX/dosbox.exe" -conf "..\Alien Breed\dosboxAB.conf" -conf "..\Alien Breed\dosboxAB_single.conf" -noconsole -c exit]
        * Graphic Mode Setup	["DOSBOX/GOGDOSConfig.exe" GOGALIENBREED]
        * Settings	["DOSBOX/dosbox.exe" -conf "..\Alien Breed\dosboxAB.conf" -conf "..\Alien Breed\dosboxAB_settings.conf" -noconsole -c exit]
        * Manual	["Alien Breed/manual.pdf" ]
        * Key Bindings	["Alien Breed/keybindings.txt" ]
        * Alien Breed Tower Assault	["DOSBOX/dosbox.exe" -conf "..\Alien Breed Tower Assault\dosboxABTA.conf" -conf "..\Alien Breed Tower Assault\dosboxABTA_single.conf" -noconsole -c exit]
        * Graphic Mode Setup	["DOSBOX/GOGDOSConfig.exe" GOGALIENBREEDTA]
        * Manual	["Alien Breed Tower Assault/manual.pdf" ]

dosboxAB.conf:

    [dosbox]
    memsize=31
    [cpu]
    core=dynamic
    cputype=486_slow
    [mixer]
    rate=22050
    blocksize=1024
    prebuffer=80
    [sblaster]
    type=sb16
    base=220
    irq=7
    dma=1
    hdma=5
    mixer=true
    oplmode=auto
    oplrate=22050

dosboxAB_single.conf:

    [IPX]
    Enable=0
    Connection=0
    ipx=false
    [autoexec]
    mount C "..\Alien Breed"
    c:
    cls
    @echo off
    Alien.exe
    exit

dosboxAB_settings.conf:

    [sdl]
    fullscreen=false
    [IPX]
    Enable=0
    Connection=0
    ipx=false
    [autoexec]
    mount C "..\Alien Breed"
    c:
    cls
    @echo off
    config
    exit

dosboxABTA.conf:

    [dosbox]
    memsize=31
    [cpu]
    core=dynamic
    cputype=486_slow
    [mixer]
    rate=22050
    blocksize=2048
    prebuffer=80
    [sblaster]
    type=sb1
    base=220
    irq=5
    dma=1
    hdma=5
    mixer=true
    oplmode=auto
    oplrate=22050

dosboxABTA_single.conf:

    [IPX]
    Enable=1
    Connection=1
    ipx=true
    [autoexec]
    mount C "..\Alien Breed Tower Assault"
    c:
    cls
    @echo off
    c:
    TA.exe
    exit
