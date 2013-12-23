DOSBox

* PlayOnLinux 4.1.9-dev
    - Tested with Wine 1.4-dos_support_0.5
    - Install path Program Files/GOG.com/Realms of Arkania Pack/
    - Shortcuts:
        * Manual	["Realms of Arkania 1/MANUAL.PDF" ]
        * Cluebook	["Realms of Arkania 1/Cluebook.pdf" ]
        * Password reference card	["Realms of Arkania 1/passwords.pdf" ]
        * Graphic mode setup	["Graphic mode setup.exe" GOGREALMS1]
        * Realms of Arkania 1	["DOSBOX/dosbox.exe" -conf dosboxrealms1.conf -noconsole -c "exit"]
        * Manual	["Realms of Arkania 2/Manual.pdf" ]
        * Star Trail - Cluebook	["Realms of Arkania 2/Cluebook.pdf" ]
        * Password reference card	["Realms of Arkania 2/passwords.pdf" ]
        * Graphic mode setup	["Graphic mode setup.exe" GOGREALMS2]
        * Realms of Arkania 2	["DOSBOX/dosbox.exe" -conf dosboxrealms2.conf -noconsole -c "exit"]

dosboxrealms1.conf:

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
    intro
    bladem
    exit

dosboxrealms2.conf:

    same, but
    [autoexec]
    @ECHO OFF
    mount C "."
    c:
    cls
    STAR
    exit

GOG installer v2

* PlayOnLinux 4.2.2-dev
    - Tested with 1.4-dos_support_0.6
    - Install path GOG Games/Realms of Arkania Pack/
    - Shortcuts:
        * Realms of Arkania	["DOSBOX/DOSBox.exe" -conf "..\Realms of Arkania 1\dosbox_realms1.conf" -conf "..\Realms of Arkania 1\dosbox_realms1_single.conf" -noconsole -c exit]
        * Graphic Mode Setup	["DOSBOX/GOGDOSConfig.exe" GOGREALMS1]
        * Settings	["DOSBOX/DOSBox.exe" -conf "..\Realms of Arkania 1\dosbox_realms1.conf" -conf "..\Realms of Arkania 1\dosbox_realms1_settings.conf" -noconsole -c exit]
        * Manual	["Realms of Arkania 1/MANUAL.PDF" ]
        * Cluebook	["Realms of Arkania 1/Cluebook.pdf" ]
        * Password reference card	["Realms of Arkania 1/passwords.pdf" ]
        * Realms of Arkania 2	["DOSBOX/DOSBox.exe" -conf "..\Realms of Arkania 2\dosbox_realms2.conf" -conf "..\Realms of Arkania 2\dosbox_realms2_single.conf" -noconsole -c exit]
        * Graphic Mode Setup	["DOSBOX/GOGDOSConfig.exe" GOGREALMS2]
        * Settings	["DOSBOX/DOSBox.exe" -conf "..\Realms of Arkania 2\dosbox_realms2.conf" -conf "..\Realms of Arkania 2\dosbox_realms2_settings.conf" -noconsole -c exit]
        * Manual	["Realms of Arkania 2/Manual.pdf" ]
        * Star Trail - Cluebook	["Realms of Arkania 2/Cluebook.pdf" ]
        * Password reference card	["Realms of Arkania 2/passwords.pdf" ]

dosbox_realms1.conf:

    [dosbox]
    memsize=16
    [cpu]
    core=auto
    cputype=auto
    cycles=fixed 12000
    [mixer]
    rate=44100
    blocksize=1024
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

dosbox_realms1_single.conf:

    [autoexec]
    @ECHO OFF
    mount C "..\Realms of Arkania 1"
    c:
    cls
    intro
    bladem
    exit

dosbox_realms1_settings.conf:

    [autoexec]
    @ECHO OFF
    mount C "..\Realms of Arkania 1"
    c:
    cls
    sound.bat
    exit

dosbox_realms2.conf:

    same as dosbox_realms1.conf

dosbox_realms2_single.conf:

    [autoexec]
    @ECHO OFF
    mount C "..\Realms of Arkania 2"
    c:
    cls
    STAR
    exit

dosbox_realms2_settings.conf:

    [autoexec]
    @ECHO OFF
    mount C "..\Realms of Arkania 2"
    c:
    cls
    sound
    exit
