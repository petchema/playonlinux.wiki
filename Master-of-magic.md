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

GOG Installer v2

* PlayOnLinux 4.1.9-dev
    - Tested with With 1.4-dos_support_0.6
    - Install path GOG Games/Master of Magic/
    - Shortcuts:
        * Master of Magic	["DOSBOX/DOSBox.exe" -conf "C:\GOG Games\Master of Magic\dosboxMOM.conf" -conf "C:\GOG Games\Master of Magic\dosboxMOM_single.conf" -noconsole -c exit]
        * Graphic Mode Setup	["DOSBOX/GOGDOSConfig.exe" GOGMASTEROFMAGIC]
        * Readme	["README.TXT" ]
        * Manual	["manual.pdf" ]
        * Spellbook	["spellbook.pdf" ]

dosboxMOM.conf:

    [dosbox]
    memsize=16
    [cpu]
    core=auto
    cputype=auto
    cycles=auto
    [mixer]
    rate=44100
    blocksize=2048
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

dosboxMOM_single.conf:

    [autoexec]
    @ECHO OFF
    mount C ".."
    c:
    cls
    magic.exe
    exit
