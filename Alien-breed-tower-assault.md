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
