(DOSBox)
* PlayOnLinux 4.1.8-dev
    - Tested with 1.4-dos_support_0.5
    - Install path Program Files/GOG.com/Master Of Magic/
    - Shortcuts:
        * Manual	["manual.pdf" ]
        * Readme	["README.TXT" ]
        * Spellbook	["spellbook.pdf" ]
        * Graphic mode setup	["Graphic mode setup.exe" GOGMASTEROFMAGIC]
        * Master of Magic	["DOSBOX/dosbox.exe" -conf dosboxMOM.conf -noconsole -c "exit"]

dosboxMOM.conf:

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
    magic.exe
    exit
