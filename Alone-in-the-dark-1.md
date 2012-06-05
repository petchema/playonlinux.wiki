(DOSBox)
* PlayOnLinux 4.1.2-dev
    - Tested with 1.4-dos_suppport_0.4
    - Install path Program Files/GOG.com/Alone in the Dark/
    - Shortcuts:
        * Manual	["manual.pdf" ]
        * Setup	["DOSBOX/DOSBox.exe" -conf dosboxAlone1_setup.conf]
        * Jack in the Dark	["DOSBOX/DOSBox.exe" -conf dosboxAlone1_addon.conf]
        * Graphic mode setup	["Graphic mode setup.exe" GOGALONE1]
        * Alone in the Dark	["DOSBOX/DOSBox.exe" -conf dosboxAlone1.conf -noconsole -c "exit"]

dosboxAlone1.conf:

    [dosbox]
    memsize=30
    [cpu]
    core=simple
    cputype=pentium_slow
    cycles=11000
    [mixer]
    nosound=false
    rate=44100
    blocksize=1024
    prebuffer=240
    [sblaster]
    sbtype=sb16
    sbbase=220
    irq=7
    dma=1
    hdma=5
    mixer=true
    oplmode=auto
    oplrate=22050
    [autoexec]
    mount C .
    imgmount D "GAME.INST" -t iso
    c:
    cls
    CD INDARK
    INDARK
    exit

dosboxAlone1_setup.conf:

    same, but
    [autoexec]
    mount C .
    imgmount D "GAME.INST" -t iso
    c:
    cls
    CD INDARK
    INSTALL
    exit

dosboxAlone1_addon.conf:

    same, but
    [autoexec]
    mount C .
    imgmount D "GAME.INST" -t iso
    c:
    cls
    CD JACK
    indark2 16 1
    cleardrv >NUL
    exit
