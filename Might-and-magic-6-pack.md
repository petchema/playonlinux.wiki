* PlayOnLinux 4.0.19-dev
    - Tested with 1.4-dos_support_0.4
    - Directory Program Files/GOG.com/Might & Magic VI Limited Edition
    - Shortcuts:
        * Manual	["Might and Magic 1 - Book I/Manual.pdf" ]
        * Readme	["Might and Magic 1 - Book I/Readme.txt" ]
        * Might and Magic 1 - Book I	["DOSBOX/dosbox.exe" -conf dosboxMM1.conf -noconsole -c "exit"]
        * Manual	["Might and Magic 2 - Gates to Another World/Manual.pdf" ]
        * Might and Magic 2 - Gates to Another World	["DOSBOX/dosbox.exe" -conf dosboxMM2.conf -noconsole -c "exit"]
        * Manual	["Might and Magic 3 - Isles of Terra/Manual.pdf" ]
        * Password reference card	["Might and Magic 3 - Isles of Terra/keys_3_5.pdf" ]
        * Might and Magic 3 - Isles of Terra	["DOSBOX/dosbox.exe" -conf dosboxMM3.conf -noconsole -c "exit"]
        * Manual	["Might and Magic 4-5 -  World of Xeen/Manual_world_of_xeen.pdf" ]
        * Password reference card	["Might and Magic 4-5 -  World of Xeen/keys_3_5.pdf" ]
        * Might and Magic 4-5 - World of Xeen	["DOSBOX/dosbox.exe" -conf dosboxMM4-5.conf -noconsole -c "exit"]
        * Manual	["Might and Magic - Swords of Xeen/Manual_Swords_of_Xeen.PDF" ]
        * Might and Magic - Swords of Xeen	["DOSBOX/dosbox.exe" -conf dosboxMM5a.conf -noconsole -c "exit"]
        * Manual	["Might and Magic 6 - The Mandate of Heaven/Manual.pdf" ]
        * Readme	["Might and Magic 6 - The Mandate of Heaven/Readme.txt" ]
        * Might and Magic 6 - The Mandate of Heaven	["Might and Magic 6 - The Mandate of Heaven/MM6.exe" ]

dosboxMM1.conf:

    [dosbox]
    memsize=16
    [cpu]
    core=auto
    cycles=2000
    [IPX]
    Enable=1
    Connection=1
    ipx=true
    [autoexec]
    @ECHO OFF
    mount C "."
    c:
    cls
    mm.exe
    exit

dosboxMM2.conf:

    [dosbox]
    memsize=16
    [cpu]
    core=auto
    cycles=8000
    [IPX]
    Enable=1
    Connection=1
    ipx=true
    [autoexec]
    @ECHO OFF
    mount C "."
    c:
    cls
    loadfix -4 mm2.exe
    exit

dosboxMM3.conf:

    [dosbox]
    memsize=16
    [cpu]
    core=auto
    cycles=8000
    [IPX]
    Enable=1
    Connection=1
    ipx=true
    [autoexec]
    @ECHO OFF
    mount C "."
    c:
    cls
    mm3.com
    exit

dosboxMM4-5.conf:

    [dosbox]
    memsize=16
    [cpu]
    core=auto
    cycles=max
    [IPX]
    Enable=1
    Connection=1
    ipx=true
    [autoexec]
    @ECHO OFF
    mount C "."
    c:
    cls
    xeen.exe
    exit

dosboxMM5a.conf:

    [dosbox]
    memsize=16
    [cpu]
    core=auto
    cycles=max
    [IPX]
    Enable=1
    Connection=1
    ipx=true
    [autoexec]
    @ECHO OFF
    mount C "."
    c:
    cls
    swords.exe
    exit

GOG Installer v2

* PlayOnLinux 4.1.9-dev
    - Tested with With 1.4-dos_support_0.6
    - Install path GOG Games/Might and Magic VI Limited Edition/
    - Shortcuts:
        * Might and Magic 1 - Book I	["DOSBOX/DOSBox.exe" -conf "..\Might and Magic 1\dosboxMM1.conf" -conf "..\Might and Magic 1\dosboxMM1_single.conf" -noconsole -c exit]
        * Graphic Mode Setup	["DOSBOX/GOGDOSConfig.exe" GOGMM1]
        * Readme	["Might and Magic 1/Readme.txt" ]
        * Manual	["Might and Magic 1/Manual.pdf" ]
        * Might and Magic 2 - Gates to Another World	["DOSBOX/DOSBox.exe" -conf "..\Might and Magic 2\dosboxMM2.conf" -conf "..\Might and Magic 2\dosboxMM2_single.conf" -noconsole -c exit]
        * Graphic Mode Setup	["DOSBOX/GOGDOSConfig.exe" GOGMM2]
        * Manual	["Might and Magic 2/Manual.pdf" ]
        * Might and Magic 3 - Isles of Terra	["DOSBOX/DOSBox.exe" -conf "..\Might and Magic 3\dosboxMM3.conf" -conf "..\Might and Magic 3\dosboxMM3_single.conf" -noconsole -c exit]
        * Graphic Mode Setup	["DOSBOX/GOGDOSConfig.exe" GOGMM3]
        * Settings	["DOSBOX/DOSBox.exe" -conf "..\Might and Magic 3\dosboxMM3.conf" -conf "..\Might and Magic 3\dosboxMM3_settings.conf" -noconsole -c exit]
        * Manual	["Might and Magic 3/Manual.pdf" ]
        * Password reference card	["Might and Magic 3/keys_3_5.pdf" ]
        * Might and Magic 4-5 - World of Xeen	["DOSBOX/DOSBox.exe" -conf "..\Might and Magic 4-5\dosboxMM4-5.conf" -conf "..\Might and Magic 4-5\dosboxMM4-5_single.conf" -noconsole -c exit]
        * Graphic Mode Setup	["DOSBOX/GOGDOSConfig.exe" GOGMM45]
        * Settings	["DOSBOX/DOSBox.exe" -conf "..\Might and Magic 4-5\dosboxMM4-5.conf" -conf "..\Might and Magic 4-5\dosboxMM4-5_settings.conf" -noconsole -c exit]
        * Manual	["Might and Magic 4-5/Manual_world_of_xeen.pdf" ]
        * Password reference card	["Might and Magic 4-5/keys_3_5.pdf" ]
        * Might and Magic 4-5 - World of Xeen (Full Speech)	["DOSBOX/DOSBox.exe" -conf "..\Might and Magic 4-5\dosboxMM4-5.conf" -conf "..\Might and Magic 4-5\dosboxMM4-5_singleCD.conf" -noconsole -c exit]
        * Settings (Full Speech)	["DOSBOX/DOSBox.exe" -conf "..\Might and Magic 4-5\dosboxMM4-5.conf" -conf "..\Might and Magic 4-5\dosboxMM4-5_settingsCD.conf" -noconsole -c exit]
        * Might and Magic - Swords of Xeen	["DOSBOX/DOSBox.exe" -conf "..\Might and Magic - Swords of Xeen\dosboxMM5a.conf" -conf "..\Might and Magic - Swords of Xeen\dosboxMM5a_single.conf" -noconsole -c exit]
        * Graphic Mode Setup	["DOSBOX/GOGDOSConfig.exe" GOGMM5SORWDA]
        * Manual	["Might and Magic - Swords of Xeen/Manual_Swords_of_Xeen.PDF" ]
        * Might and Magic 6 - The Mandate of Heaven	["Might and Magic 6/MM6.exe" ]
        * Readme	["Might and Magic 6/Readme.txt" ]
        * Manual	["Might and Magic 6/Manual.pdf" ]

dosboxMM1.conf:

    [dosbox]
    memsize=32
    [cpu]
    core=auto
    cputype=auto
    cycles=fixed 1500
    [mixer]
    rate=22050
    blocksize=2048
    prebuffer=40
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
    [gus]
    gus=false

dosboxMM1_single.conf:

    [IPX]
    ipx=false
    [autoexec]
    @ECHO OFF
    mount C "..\Might and Magic 1"
    c:
    cls
    mm.exe
    exit

dosboxMM2.conf:

    [dosbox]
    memsize=32
    [cpu]
    core=auto
    cputype=auto
    cycles=fixed 8000
    [mixer]
    rate=22050
    blocksize=2048
    prebuffer=40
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
    [gus]
    gus=false

dosboxMM2_single.conf:

    [IPX]
    ipx=false
    [autoexec]
    @ECHO OFF
    mount C "..\Might and Magic 2"
    c:
    cls
    loadfix -4 mm2.exe
    exit

dosboxMM3.conf:

    [dosbox]
    memsize=32
    [cpu]
    core=auto
    cputype=auto
    cycles=fixed 8000
    [mixer]
    rate=22050
    blocksize=2048
    prebuffer=40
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
    [gus]
    gus=false

dosboxMM3_single.conf:

    [IPX]
    ipx=false
    [autoexec]
    @ECHO OFF
    mount C "..\Might and Magic 3"
    c:
    cls
    mm3.com
    exit

dosboxMM3_settings.conf:

    [IPX]
    ipx=false
    [autoexec]
    @ECHO OFF
    mount C "..\Might and Magic 3"
    c:
    cls
    install.exe
    exit

dosboxMM4-5.conf:

    [dosbox]
    memsize=16
    [cpu]
    core=auto
    cycles=fixed 20000
    [mixer]
    rate=22050
    blocksize=2048
    prebuffer=80
    [sblaster]
    sbtype=sb16
    sbbase=220
    irq=7
    dma=1
    hdma=5
    mixer=true
    oplmode=auto
    oplrate=22050
    [gus]
    gus=false

dosboxMM4-5_single.conf:

    [IPX]
    ipx=false
    [autoexec]
    @ECHO OFF
    mount C "..\Might and Magic 4-5"
    c:
    cls
    xeen.exe
    exit

dosboxMM4-5_settings.conf:

    [IPX]
    ipx=false
    [autoexec]
    @ECHO OFF
    mount C "..\Might and Magic 4-5"
    c:
    cls
    install.exe
    exit

dosboxMM4-5_singleCD.conf:

    [IPX]
    ipx=false
    [autoexec]
    @ECHO OFF
    mount C "..\Might and Magic 4-5\"
    imgmount d "..\Might and Magic 4-5\game1.inst" "..\Might and Magic 4-5\game2.inst" -t iso
    c:
    cd world
    cls
    xeen.exe
    exit

dosboxMM4-5_settingsCD.conf:

    [IPX]
    ipx=false
    [autoexec]
    @ECHO OFF
    mount C "..\Might and Magic 4-5\"
    imgmount d "..\Might and Magic 4-5\game1.inst" "..\Might and Magic 4-5\game2.inst" -t iso
    c:
    cd world
    cls
    install.exe
    exit

dosboxMM5a.conf:

    [dosbox]
    memsize=32
    [cpu]
    core=auto
    cputype=auto
    cycles=max
    [mixer]
    rate=22050
    blocksize=2048
    prebuffer=40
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
    [gus]
    gus=false

dosboxMM5a_single.conf:

    [IPX]
    ipx=false
    [autoexec]
    @ECHO OFF
    mount C "..\Might and Magic - Swords of Xeen"
    c:
    cls
    swords.exe
    exit
