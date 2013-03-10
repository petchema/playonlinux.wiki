* PlayOnLinux 4.1.10-dev
    - Tested with 1.4-dos_support_0.6
    - Install path GOG Games/Wing Commander Privateer/
    - Shortcuts:
        * Wing Commander Privateer	["DOSBOX/DOSBox.exe" -conf "..\dosboxPRIV.conf" -conf "..\dosboxPRIV_single.conf" -noconsole -c exit]
        * Graphic Mode Setup	["DOSBOX/GOGDOSConfig.exe" GOGWINGCOMMANDERPRIVATEER]
        * Manual	["manual.pdf" ]
        * Reference Card	["reference_guide.pdf" ]
        * Righteous Fire	["DOSBOX/DOSBox.exe" -conf "C:\GOG Games\Wing Commander Privateer\dosboxPRIV.conf" -conf "C:\GOG Games\Wing Commander Privateer\dosboxPRIV_RF.conf" -noconsole -c exit]

dosboxPRIV.conf:

    [dosbox]
    memsize=16
    [cpu]
    core=auto
    cycles=max
    [mixer]
    rate=22050
    blocksize=2048
    prebuffer=240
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
    [ipx]
    ipx=false

dosboxPRIV_single.conf:

    [autoexec]
    mount C ".."
    imgmount d "..\game.gog" -t iso -fs iso
    c:
    cls
    priv.exe
    exit

dosboxPRIV_RF.conf:

    [autoexec]
    mount C ".."
    imgmount d "..\game.gog" -t iso -fs iso
    c:
    cls
    priv r
    exit
