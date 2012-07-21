(DOSBox)
* PlayOnLinux 4.1.4-dev
    - Tested with 1.4-dos_support_0.5
    - Install path Program Files/GOG.com/The Pandora Directive/
    - Shortcuts:
        * Readme.txt	["README.TXT" ]
        * Graphic mode setup	["Graphic mode setup.exe" GOGTEX4]
        * The Pandora Directive	["DOSBOX/dosbox.exe" -conf dosboxtex4.conf -noconsole -c "exit"]

dosboxtex4.conf:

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
    [autoexec]
    @ECHO OFF
    mount C "."
    MOUNT D D:\ -t cdrom
    c:
    cls
    set dos4gvm=
    tex4.exe %1 %2 %3 %4
    exit
