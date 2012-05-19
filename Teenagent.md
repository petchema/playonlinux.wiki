(DOSBox)

* PlayOnLinux 4.1.1-dev
    - Tested with 1.4-dos_support_0.4
    - Install path Program Files/GOG.com/Teenagent/
    - Shortcuts:
        * Graphic mode setup	["Graphic mode setup.exe" GOGTEENAGENT]
        * Teenagent	["DOSBOX/dosbox.exe" -conf dosboxTeenagent.conf -noconsole -c "exit"]

dosboxTeenagent.conf:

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
    TEENAGNT.EXE
    exit
