DOSBox

* PlayOnLinux 4.1.1-dev
    - Tested with 1.4-dos_support_0.4
    - Install path Program Files/GOG.com/Syndicate/
    - Shortcuts:
        * Manual	["manual.pdf" ]
        * Graphic mode setup	["Graphic mode setup.exe" GOGSYNDICATE]
        * Syndicate	["DOSBOX/DOSBox.exe" -conf dosboxSyndicate.conf -noconsole -c "exit"]

dosboxSyndicate.conf:

    [cpu]
    core=auto
    cputype=auto
    cycles=8000
    [mixer]
    prebuffer=240
    [sblaster]
    sbtype=sb16
    sbbase=220
    irq=7
    dma=1
    hdma=5
    sbmixer=true
    oplmode=auto
    oplemu=default
    oplrate=22050
    [autoexec]
    @echo off
    mount C "."
    c:
    cls
    @main >nul: /iirq7  /idma1 /iio$220 /c0
    exit
