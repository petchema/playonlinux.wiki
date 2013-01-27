(DOSBox)

* PlayOnLinux 4.1.10-dev
    - Tested with Wine 1.4-dos_support_0.6
    - Install path GOG Games/Wing Commander III - Heart of the Tiger/
    - Shortcuts:
        * Wing Commander III	["DOSBOX/DOSBox.exe" -conf "C:\GOG Games\Wing Commander III - Heart of the Tiger\dosboxWC3.conf" -conf "C:\GOG Games\Wing Commander III - Heart of the Tiger\dosboxWC3_single.conf" -noconsole -c exit]
        * Graphic Mode Setup	["DOSBOX/GOGDOSConfig.exe" GOGWINGCOMMANDER3]
        * Settings	["DOSBOX/DOSBox.exe" -conf "C:\GOG Games\Wing Commander III - Heart of the Tiger\dosboxWC3.conf" -conf "C:\GOG Games\Wing Commander III - Heart of the Tiger\dosboxWC3_settings.conf" -noconsole -c exit]
        * Manual	["manual.pdf" ]

dosboxWC3.conf:

    [dosbox]
    memsize=30
    [cpu]
    core=auto
    cycles=max
    [mixer]
    rate=22050
    blocksize=2048
    prebuffer=10000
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

dosboxWC3_single.conf:

    [autoexec]
    @echo off
    mount C ".."
    imgmount D "..\DATA.DAT" -t iso
    d:
    cls
    wc3.exe
    exit

dosboxWC3_settings.conf:

    [autoexec]
    @echo off
    mount C ".."
    imgmount D "..\DATA.DAT" -t iso
    d:
    cls
    wc3.exe -install
    exit
