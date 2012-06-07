(DOSBox)
* PlayOnLinux 4.1.2-dev
    - Tested with 1.4-dos_support_0.5
    - Install path Program Files/GOG.com/Alone in the Dark 3/
    - Shortcuts:
        * Mastery Examiner	["handout.pdf" ]
        * Manual	["manual.pdf" ]
        * Setup	["DOSBOX/DOSBox.exe" -conf dosboxAlone3_setup.conf]
        * Graphic mode setup	["Graphic mode setup.exe" GOGALONE3]
        * Alone in the Dark 3	["DOSBOX/DOSBox.exe" -conf dosboxAlone3.conf -noconsole -c "exit"]

dosboxAlone3.conf:

    [dosbox]
    memsize=30
    [cpu]
    core=simple
    cputype=486_slow
    cycles=19000
    [mixer]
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
    CD INDARK3
    AITD3
    exit

dosboxAlone3_setup.conf:

    same, but
    [autoexec]
    mount C .
    imgmount D "GAME.INST" -t iso
    c:
    cls
    CD INDARK3
    INSTALL
    exit
