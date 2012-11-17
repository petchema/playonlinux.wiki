(DOSBox)

* PlayOnLinux 4.1.9-dev
    - Tested with 1.4-dos_support_0.6
    - gdiplus.dll
    - Install path GOG Games/Crusader No Remorse/
    - Shortcuts:
        * Crusader No Remorse	["DOSBOX/DOSBox.exe" -conf "C:\GOG Games\Crusader No Remorse\dosboxCRUSADER.conf" -conf "C:\GOG Games\Crusader No Remorse\dosboxCRUSADER_single.conf" -noconsole -c exit]
        * Graphic Mode Setup	["DOSBOX/GOGDOSConfig.exe" GOGCRUSADERNOREMORSE]
        * Settings	["DOSBOX/DOSBox.exe" -conf "C:\GOG Games\Crusader No Remorse\dosboxCRUSADER.conf" -conf "C:\GOG Games\Crusader No Remorse\dosboxCRUSADER_settings.conf" -noconsole -c exit]
        * Readme	["README.TXT" ]
        * Manual	["manual.pdf" ]

dosboxCRUSADER.conf:

    [dosbox]
    memsize=32
    [cpu]
    core=auto
    cycles=max
    [mixer]
    prebuffer=240
    [sblaster]
    type=sb16
    base=220
    irq=5
    dma=1
    hdma=5
    mixer=true
    oplmode=auto
    oplrate=22050
    [gus]
    gus=false

dosboxCRUSADER_single.conf:

    [autoexec]
    mount C ..
    imgmount d "..\game.gog" -t iso -fs iso
    c:
    cls
    CRUSADER.EXE
    exit

dosboxCRUSADER_settings.conf:

    [autoexec]
    mount C ..
    imgmount d "..\game.gog" -t iso -fs iso
    c:
    cls
    Install.EXE
    exit
