* PlayOnLinux 4.1.10-dev
    - Tested with 1.4-dos_support_0.6
    - Install path GOG Games/Duke Nukem 1+2/
    - Shortcuts:
        * Duke Nukem 1 and 2	["DOSBOX/DOSBox.exe" -conf "C:\GOG Games\Duke Nukem 1+2\dosbox_duke.conf" -conf "C:\GOG Games\Duke Nukem 1+2\dosbox_duke_single.conf" -noconsole -c exit]
        * Graphic Mode Setup	["DOSBOX/GOGDOSConfig.exe" GOGDUKENUKEM12]
        * Manual	["manual.pdf" ]
        * Hints	["hintsheet.pdf" ]

dosbox_duke.conf:

    [dosbox]
    memsize=16
    [cpu]
    core=auto
    cycles=auto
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
    mixer=true
    oplmode=auto
    oplrate=22050
    [gus]
    gus=false

dosbox_duke_single.conf:

    [ipx]
    ipx=false
    [autoexec]
    @echo off
    mount C ".."
    c:
    cls
    ECHO ESC[42;1m<C9><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD>
    <CD>ͻ
    ECHO <BA> ------------------------------------------ <BA>
    ECHO <BA> Duke Nukem Pack                            <BA>
    ECHO <BA> ------------------------------------------ <BA>
    ECHO <BA>  1) Duke Nukem Ep.1: Sharpnel City         <BA>
    ECHO <BA>  2) Duke Nukem Ep.2: Mission: Moonbase     <BA>
    ECHO <BA>  3) Duke Nukem Ep.3: Trapped in the Future <BA>
    ECHO <BA>                                            <BA>
    ECHO <BA>  4) Duke Nukem 2                           <BA>
    ECHO <BA> ------------------------------------------ <BA>
    ECHO <BA>  5) exit program                           <BA>
    ECHO <BA> ------------------------------------------ <BA>
    ECHO <C8><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD>
<CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD><CD>ͼESC[0m
    
    choice /c12345 /s Which game do you want to run? [1-5]: /n 
    if errorlevel 5 goto exit
    if errorlevel 4 goto dn2
    if errorlevel 3 goto e3
    if errorlevel 2 goto e2
    if errorlevel 1 goto e1
    
    :e1
    @echo off
    dn1.exe
    exit
    
    :e2
    @echo off
    dn2.exe
    exit
    
    :e3
    @echo off
    dn3.exe
    exit
    
    :dn2
    @echo off
    CONFIG -set "cycles=8000"
    cls
    nukem2.exe
    exit
    
    :exit
    exit
