(DOSBox)

* PlayOnLinux 4.1.9
    - Tested with Wine 1.4-dos_support_0.6
    - Install path GOG Games/Bioforge/
    - Shortcuts:
        * Bioforge	["DOSBOX/DOSBox.exe" -conf "C:\GOG Games\Bioforge\dosboxBIO.conf" -conf "C:\GOG Games\Bioforge\dosboxBIO_single.conf" -noconsole -c exit]
        * Graphic Mode Setup	["DOSBOX/GOGDOSConfig.exe" GOGBIOFORGE]
        * Settings	["DOSBOX/DOSBox.exe" -conf "C:\GOG Games\Bioforge\dosboxBIO.conf" -conf "C:\GOG Games\Bioforge\dosboxBIO_settings.conf" -noconsole -c exit]

dosboxBIO.conf:

    [dosbox]
    memsize=16
    [cpu]
    core=auto
    cputype=auto
    cycles=35000
    [mixer]
    blocksize=2048
    prebuffer=40
    [sblaster]
    sbtype=sb16
    sbbase=220
    irq=5
    dma=1
    hdma=5

dosboxBIO_single.conf:

    [autoexec]
    @echo off
    mount C ..
    c:
    cd Bioforge
    cls
    BIOFORGE.EXE
    exit

dosboxBIO_settings.conf:

    [autoexec]
    @echo off
    mount C ..
    c:
    cd Bioforge
    cls
    INSTALL.EXE
    exit

* PlayOnLinux 4.1.10-dev
    - Tested with Wine 1.4-dos_support_0.6
    - Install path GOG Games/Bioforge/
    - Shortcuts:
        * Bioforge	["DOSBOX/DOSBox.exe" -conf "..\dosboxBIO.conf" -conf "..\dosboxBIO_single.conf" -noconsole -c exit]
        * Graphic Mode Setup	["DOSBOX/GOGDOSConfig.exe" GOGBIOFORGE]
        * Settings	["DOSBOX/DOSBox.exe" -conf "..\dosboxBIO.conf" -conf "..\dosboxBIO_settings.conf" -noconsole -c exit]
        * Manual	["BioForge - Manual.pdf" ]
        * Field Personnel File	["BioForge - Field Personnel File.pdf" ]
        * Reference Card	["BioForge - Reference Card.pdf" ]
