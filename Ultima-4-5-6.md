* PlayOnLinux 4.2.6-dev
    - Script contributed by Daemonburrito
    - Tested with 1.6.2-dos_support_0.6
    - Install path GOG Games/Ultima Second Trilogy/
    - Shortcuts:
        * Ultima IV     ["DOSBOX/DOSBox.exe" -conf "..\Ultima 4\dosboxULTIMA4.conf" -conf "..\Ultima 4\dosboxULTIMA4_single.conf" -noconsole -c exit]
        * Graphic Mode Setup    ["DOSBOX/GOGDOSConfig.exe" GOGULTIMA4]
        * Manual        ["Ultima 4/manual.pdf" ]
        * Ultima V      ["DOSBOX/DOSBox.exe" -conf "..\Ultima 5\dosboxULTIMA5.conf" -conf "..\Ultima 5\dosboxULTIMA5_single.conf" -noconsole -c exit]
        * Graphic Mode Setup    ["DOSBOX/GOGDOSConfig.exe" GOGULTIMA5]
        * Manual        ["Ultima 5/manual.pdf" ]
        * Ultima VI     ["DOSBOX/DOSBox.exe" -conf "..\Ultima 6\dosboxULTIMA6.conf" -conf "..\Ultima 6\dosboxULTIMA6_single.conf" -noconsole -c exit]
        * Graphic Mode Setup    ["DOSBOX/GOGDOSConfig.exe" GOGULTIMA6]
        * Manual        ["Ultima 6/manual.pdf" ]

dosboxULTIMA4.conf:

    [dosbox]
    memsize=16
    [cpu]
    core=auto
    cycles=500
    [mixer]
    rate=22050
    blocksize=2048
    prebuffer=10
    [sblaster]
    sbtype=sbpro1
    sbbase=220
    irq=5
    dma=1
    hdma=5
    mixer=true
    oplmode=auto
    oplrate=22050
    [gus]
    gus=false
    [joystick]
    joysticktype=auto
    timed=true
    autofire=false
    swap34=false
    buttonwrap=true
    [IPX]
    Enable=0
    Connection=0
    ipx=false

dosboxULTIMA4_single.conf:

    [autoexec]
    @ECHO OFF
    cls
    mount C "..\Ultima 4"
    c:
    cls
    ultima.com
    exit

dosboxULTIMA5.conf:

    [dosbox]
    memsize=16
    [cpu]
    core=simple
    cputype=386_slow
    cycles=5000
    [mixer]
    rate=44100
    blocksize=1024
    prebuffer=20
    [sblaster]
    sbtype=sbpro1
    sbbase=220
    irq=5
    dma=1
    hdma=5
    sbmixer=true
    oplmode=auto
    oplemu=default
    oplrate=44100
    [gus]
    gus=false
    [joystick]
    joysticktype=auto
    timed=true
    autofire=false
    swap34=false
    buttonwrap=false
    [ipx]
    Enable=0
    Connection=0
    ipx=false

dosboxULTIMA5_single.conf:

    [autoexec]
    @ECHO OFF
    cls
    mount C "..\Ultima 5"
    c:
    cls
    ULTIMA.EXE
    exit

dosboxULTIMA6.conf:

    [dosbox]
    memsize=16
    [cpu]
    core=simple
    cputype=386_slow
    cycles=3000
    [mixer]
    rate=44100
    blocksize=1024
    prebuffer=20
    [sblaster]
    sbtype=sbpro1
    sbbase=220
    irq=5
    dma=1
    hdma=5
    sbmixer=true
    oplmode=auto
    oplemu=default
    oplrate=44100
    [gus]
    gus=false
    [joystick]
    joysticktype=auto
    timed=true
    autofire=false
    swap34=false
    buttonwrap=false
    [ipx]
    Enable=0
    Connection=0
    ipx=false

dosboxULTIMA6_single.conf:

    [autoexec]
    @ECHO OFF
    cls
    mount C "..\Ultima 6"
    c:
    cls
    ULTIMA6.EXE
    exit

dosboxULTIMA6_settings.conf:

    [autoexec]
    @ECHO OFF
    cls
    mount C "..\Ultima 6"
    c:
    cls
    INSTALL.EXE
    exit
