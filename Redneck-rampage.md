* COG10:
    - Install ok, creates shortcuts:
        * Redneck Rampage                                 [dosbox.exe -conf dosboxRR.conf -noconsole -c "exit"]
        * Redneck Rampage - Manual                        [Redneck Rampage\Manual.pdf]
        * Redneck Rampage - Readme                        [Redneck Rampage\readme.TXT]
        * Redneck Rampage - Setup                         [dosbox.exe -conf dosboxRR_setup.conf -noconsole]
        * Redneck Rampage - Start HOST game               [dosbox.exe -conf dosboxRR_server.conf -noconsole]
        * Redneck Rampage - Start CLIENT game             [dosbox.exe -conf dosboxRR_client.conf -noconsole]
        * Suckin' Grits on Route 66                       [dosbox.exe -conf dosbox66.conf -noconsole -c "exit"]
        * Suckin' Grits on Route 66 - Readme Route66      [Redneck Rampage\ROUTE66.TXT]
        * Suckin' Grits on ROute 66 - Setup               [dosbox.exe -conf dosbox66_setup.conf -noconsole]
        * Suckin' Grits on Route 66 - Start HOST game     [dosbox.exe -conf dosbox66_server.conf -noconsole]
        * Suckin' Grits on Route 66 - Start CLIENT game   [dosbox.exe -conf dosbox66_client.conf -noconsole]
        * Redneck Rampage Rides Again                     [dosbox.exe -conf dosboxRA.conf -noconsole -c "exit"]
        * Redneck Rampage Rides Again - Setup             [dosbox.exe -conf dosboxRA_setup.conf -noconsole]
        * Redneck Rampage Rides Again - Readme            [Redneck Rides Again\readme.TXT]
        * Redneck Rampage Rides Again - Start HOST game   [dosbox.exe -conf dosboxRA_server.conf -noconsole]
        * Redneck Rampage Rides Again - Start CLIENT game [dosbox.exe -conf dosboxRA_client.conf -noconsole]

GOG Installer v2

* PlayOnLinux 4.1.9-dev
    - Tested with With 1.4-dos_support_0.6
    - Install path GOG Games/Redneck Rampage Collection/
    - Shortcuts:
        * Redneck Rampage	["DOSBOX/DOSBox.exe" -conf "C:\GOG Games\Redneck Rampage Collection\Redneck Rampage\dosboxRR.conf" -conf "C:\GOG Games\Redneck Rampage Collection\Redneck Rampage\dosboxRR_single.conf" -noconsole -c exit]
        * Graphic Mode Setup	["DOSBOX/GOGDOSConfig.exe" GOGREDNECKRAMPAGE]
        * Multiplayer	["DOSBOX/GOGDOSConfig.exe" GOGREDNECKRAMPAGE NET]
        * Settings	["DOSBOX/DOSBox.exe" -conf "C:\GOG Games\Redneck Rampage Collection\Redneck Rampage\dosboxRR.conf" -conf "C:\GOG Games\Redneck Rampage Collection\Redneck Rampage\dosboxRR_settings.conf" -noconsole -c exit]
        * Readme	["Redneck Rampage/readme.TXT" ]
        * Manual	["Redneck Rampage/manual.pdf" ]
        * Suckin' Grits on Route 66	["DOSBOX/DOSBox.exe" -conf "C:\GOG Games\Redneck Rampage Collection\Redneck Rampage\dosbox66.conf" -conf "C:\GOG Games\Redneck Rampage Collection\Redneck Rampage\dosbox66_single.conf" -noconsole -c exit]
        * Graphic Mode Setup	["DOSBOX/GOGDOSConfig.exe" GOGRRSUCKINGRITSONROUTE66]
        * Multiplayer	["DOSBOX/GOGDOSConfig.exe" GOGRRSUCKINGRITSONROUTE66 NET]
        * Settings	["DOSBOX/DOSBox.exe" -conf "C:\GOG Games\Redneck Rampage Collection\Redneck Rampage\dosbox66.conf" -conf "C:\GOG Games\Redneck Rampage Collection\Redneck Rampage\dosbox66_settings.conf" -noconsole -c exit]
        * Readme	["Redneck Rampage/ROUTE66.TXT" ]
        * Redneck Rides Again	["DOSBOX/DOSBox.exe" -conf "C:\GOG Games\Redneck Rampage Collection\Redneck Rides Again\dosboxRA.conf" -conf "C:\GOG Games\Redneck Rampage Collection\Redneck Rides Again\dosboxRA_single.conf" -noconsole -c exit]
        * Graphic Mode Setup	["DOSBOX/GOGDOSConfig.exe" GOGCREDNECKRIDESAGAIN]
        * Multiplayer	["DOSBOX/GOGDOSConfig.exe" GOGCREDNECKRIDESAGAIN NET]
        * Settings	["DOSBOX/DOSBox.exe" -conf "C:\GOG Games\Redneck Rampage Collection\Redneck Rides Again\dosboxRA.conf" -conf "C:\GOG Games\Redneck Rampage Collection\Redneck Rides Again\dosboxRA_settings.conf" -noconsole -c exit]
        * Readme	["Redneck Rides Again/readme.TXT" ]

dosboxRR.conf:

    [dosbox]
    memsize=32
    [cpu]
    core=auto
    cycles=auto
    [mixer]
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

dosboxRR_single.conf:

    [ipx]
    ipx=false
    [autoexec]
    @echo off
    mount C "..\Redneck Rampage"
    imgmount d "..\Redneck Rampage\Redneck.inst" -t iso -fs iso
    c:
    cls
    fix.exe
    rr.exe
    exit

dosboxRR_server.conf:

    [IPX]
    ipx=true
    [autoexec]
    @echo off
    mount C "..\Redneck Rampage"
    imgmount d "..\Redneck Rampage\Redneck.inst" -t iso -fs iso
    c:
    cls
    IPXNET STARTSERVER
    fix.exe
    setup.exe
    exit

dosbox66.conf:

    same as dosboxRR.conf

dosbox66_single.conf!

    [ipx]
    ipx=false
    [autoexec]
    @echo off
    mount C "..\Redneck Rampage"
    imgmount d "..\Redneck Rampage\Redneck.inst" -t iso -fs iso
    c:
    cls
    fix.exe
    ROUTE66.EXE
    exit

dosbox66_server.conf:

    [IPX]
    Enable=1
    Connection=1
    ipx=true
    [autoexec]
    @echo off
    mount C "..\Redneck Rampage"
    imgmount d "..\Redneck Rampage\Redneck.inst" -t iso -fs iso
    c:
    cls
    IPXNET STARTSERVER
    fix.exe
    ROUTE66M.EXE
    exit

dosboxRA.conf:

    same as dosboxRR.conf

dosboxRA_single.conf:

    [ipx]
    ipx=false
    [autoexec]
    @echo off
    mount C "..\Redneck Rides Again"
    imgmount d "..\Redneck Rides Again\RRRAGAIN.inst" -t iso -fs iso
    c:
    cls
    ra.exe
    exit

dosboxRA_server.conf:

    [IPX]
    Enable=1
    Connection=1
    ipx=true
    [autoexec]
    @echo off
    
    mount C "..\Redneck Rides Again"
    imgmount d "..\Redneck Rides Again\RRRAGAIN.inst" -t iso -fs iso
    c:
    cls
    IPXNET STARTSERVER
    ra.exe
    exit
