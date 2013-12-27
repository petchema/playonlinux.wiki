(DOSBox)

* PlayOnLinux 4.0.20-dev
    - Tested with 1.4-dos_support_0.4
    - Install path Program Files/GOG.com/Realms of Arkania 3/
    - Shortcuts:
        * Manual	["Manual.pdf" ]
        * Readme	["README.TXT" ]
        * Graphic mode setup	["Graphic mode setup.exe" GOGREALMS3]
        * Realms of Arkania 3	["DOSBOX/dosbox.exe" -conf dosboxrealms3.conf -noconsole -c "exit"]

dosboxrealms3.conf:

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
    imgmount d ".\realms3.inst" -t iso -fs iso
    c:
    cls
    RIVA
    exit

GOG installer v2

* PlayOnLinux 4.2.2-dev
    - Tested with 1.4-dos_support_0.6
    - Install path GOG Games/Realms of Arkania 3/
    - Shorcuts:
        * Realms of Arkania 3	["DOSBOX/DOSBox.exe" -conf "..\dosbox_realms3.conf" -conf "..\dosbox_realms3_single.conf" -noconsole -c exit]
        * Graphic Mode Setup	["DOSBOX/GOGDOSConfig.exe" GOGREALMS3]
        * Settings	["DOSBOX/DOSBox.exe" -conf "..\dosbox_realms3.conf" -conf "..\dosbox_realms3_settings.conf" -noconsole -c exit]
        * Manual	["Manual.pdf" ]

dosbox_realms3.conf:

    [dosbox]
    memsize=16
    [cpu]
    core=auto
    cputype=auto
    cycles=fixed 35000
    [mixer]
    rate=44100
    blocksize=2048
    prebuffer=80
    [sblaster]
    sbtype=sb16
    sbbase=220
    irq=7
    dma=1
    hdma=5
    sbmixer=true
    oplmode=auto
    oplemu=default
    oplrate=44100
    [gus]
    gus=false
    [ipx]
    ipx=false

dosbox_realms3_single.conf:

    [autoexec]
    @ECHO OFF
    mount C ".."
    imgmount d "..\game.inst" -t iso -fs iso
    c:
    cls
    RIVA
    exit

dosbox_realms3_settings.conf:

    [sdl]
    fullscreen=false
    [autoexec]
    @ECHO OFF
    mount C ".."
    imgmount d "..\game.inst" -t iso -fs iso
    c:
    cd data
    cls
    setup.exe
    exit
