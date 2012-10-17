DOSBox

* PlayOnLinux 4.1.9-dev
    - Tested with Wine 1.4-dos_support_0.5
    - Install path Program Files/GOG.com/Torins Passage/
    - Shortcuts:
        * Manual	["Manual.pdf" ]
        * Graphic mode setup	["Graphic mode setup.exe" GOGTORINSPASSAGE]
        * Torin's Passage	["DOSBOX/DOSBox.exe" -conf dosboxTP.conf -noconsole -c "exit"]
    - Changed SoundBlaster IRQ from 5 to 7, as sound stutters with 5

dosboxTP.conf:

    [dosbox]
    memsize=16
    [cpu]
    core=dynamic
    cputype= auto 
    cycles= max
    [mixer]
    prebuffer=10
    [sblaster]
    type=sb16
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
    SIERRAH.exe
    cls
    exit
