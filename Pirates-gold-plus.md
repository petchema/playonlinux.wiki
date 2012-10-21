DOSBox

* PlayOnLinux 4.1.9-dev
    - Tested with Wine 1.4-dos_support_0.5
    - Install path Program Files/GOG.com/Pirates Pack/
    - Shortcuts:
        * Manual	["Pirates!/manual.pdf" ]
        * History Cheat Sheet	["Pirates!/codes.pdf" ]
        * Graphic mode setup	["Graphic mode setup.exe" GOGPIRATES]
        * Pirates!	["DOSBOX/DOSBox.exe" -conf dosboxP.conf -noconsole -c "exit"]
        * Flags	["Pirates GOLD/flags.pdf" ]
        * Manual	["Pirates GOLD/manual.pdf" ]
        * Graphic mode setup	["Graphic mode setup.exe" GOGPIRATESGOLD]
        * Pirates! GOLD	["DOSBOX/DOSBox.exe" -conf dosboxPGOLD.conf -noconsole -c "exit"]
    - Pirates! sound (pcspeaker) is very low on my laptop
    - Pirates! Gold gets no sound at all (?)
        * Moving everything to C:\ made it find its configuration file and fix sound

dosboxP.conf:

    [dosbox]
    memsize=30
    [cpu]
    core=normal
    cycles=auto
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
    @echo off
    mount C .
    C:
    cls
    LOADFIX
    PIR
    exit

dosboxPGOLD.conf:

    same, but
    [autoexec]
    @echo off
    mount C .
    imgmount D ".\DATA.DAT" -t iso
    C:
    cls
    D:
    CALL PIRATESG.BAT
    exit
