* PlayOnLinux 4.1.10-dev
    - Tested with 1.4-dos_support_0.6
    - Install path Program Files/GOG.com/Cannon Fodder/
    - Shortcuts:
        * Manual	["manual.pdf" ]
        * Graphic mode setup	["Graphic mode setup.exe" GOGCANNONFODDER]
        * Cannon Fodder	["DOSBOX/dosbox.exe" -conf dosboxCannonFodder.conf -noconsole -c "exit"]

dosboxCannonFodder.conf:

    [dosbox]
    memsize=16
    [cpu]
    core=auto
    cycles=max
    [mixer]
    rate=22050
    blocksize=2048
    prebuffer=10
    [sblaster]
    sbtype=sb16
    sbbase=220
    irq=5
    dma=1
    hdma=5
    mixer=true
    oplmode=auto
    oplrate=22050
    [gus]
    gus=false
    [IPX]
    Enable=0
    Connection=0
    ipx=false
    [autoexec]
    @ECHO OFF
    mount C "."
    c:
    cls
    INTRO.EXE
    CF_ENG.EXE /f
    exit
