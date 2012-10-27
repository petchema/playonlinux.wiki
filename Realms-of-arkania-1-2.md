DOSBox

* PlayOnLinux 4.1.9-dev
    - Tested with Wine 1.4-dos_support_0.5
    - Install path Program Files/GOG.com/Realms of Arkania Pack/
    - Shortcuts:
        * Manual	["Realms of Arkania 1/MANUAL.PDF" ]
        * Cluebook	["Realms of Arkania 1/Cluebook.pdf" ]
        * Password reference card	["Realms of Arkania 1/passwords.pdf" ]
        * Graphic mode setup	["Graphic mode setup.exe" GOGREALMS1]
        * Realms of Arkania 1	["DOSBOX/dosbox.exe" -conf dosboxrealms1.conf -noconsole -c "exit"]
        * Manual	["Realms of Arkania 2/Manual.pdf" ]
        * Star Trail - Cluebook	["Realms of Arkania 2/Cluebook.pdf" ]
        * Password reference card	["Realms of Arkania 2/passwords.pdf" ]
        * Graphic mode setup	["Graphic mode setup.exe" GOGREALMS2]
        * Realms of Arkania 2	["DOSBOX/dosbox.exe" -conf dosboxrealms2.conf -noconsole -c "exit"]

dosboxrealms1.conf:

    [dosbox]
    memsize=16
    [cpu]
    core=auto
    cycles=max
    [sblaster]
    sbtype=sb16
    sbbase=220
    irq=5
    dma=1
    hdma=5
    mixer=true
    oplmode=auto
    oplrate=22050
    [autoexec]
    @ECHO OFF
    mount C "."
    c:
    cls
    intro
    bladem
    exit

dosboxrealms2.conf:

    same, but
    [autoexec]
    @ECHO OFF
    mount C "."
    c:
    cls
    STAR
    exit
