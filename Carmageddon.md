* PlayOnLinux 4.1.10-dev
    - Tested with 1.4-dos_support_0.6
    - Install path Program Files/GOG.com/Carmageddon/
    - Shortcuts:
        * Carmageddon (hardware mode)	["DOSBOX/dosbox.exe" -conf dosboxCARMA3dfx.conf -noconsole]
        * Start HOST game (hardware mode)	["DOSBOX/dosbox.exe" -conf dosboxCARMA3dfx_server.conf -noconsole]
        * Start CLIENT game (hardware mode)	["DOSBOX/dosbox.exe" -conf dosboxCARMA3dfx_client.conf -noconsole]
        * Start HOST game	["DOSBOX/dosbox.exe" -conf dosboxCARMA_server.conf -noconsole]
        * Start CLIENT game	["DOSBOX/dosbox.exe" -conf dosboxCARMA_client.conf -noconsole]
        * Graphic mode setup	["Graphic mode setup.exe" GOGCARMAGEDDON]
        * Carmageddon	["DOSBOX/dosbox.exe" -conf dosboxCARMA.conf -noconsole -c "exit"]
        * Carmageddon Splat Pack (hardware mode)	["DOSBOX/dosbox.exe" -conf dosboxCARSPLAT3dfx.conf -noconsole]
        * Start HOST game (hardware mode)	["DOSBOX/dosbox.exe" -conf dosboxCARSPLAT3dfx_server.conf -noconsole]
        * Start CLIENT game (hardware mode)	["DOSBOX/dosbox.exe" -conf dosboxCARSPLAT3dfx_client.conf -noconsole]
        * Start HOST game	["DOSBOX/dosbox.exe" -conf dosboxCARSPLAT_server.conf -noconsole]
        * Start CLIENT game	["DOSBOX/dosbox.exe" -conf dosboxCARSPLAT_client.conf -noconsole]
        * Graphic mode setup	["Graphic mode setup.exe" GOGCARMAGEDDONSPLAT]
        * Carmageddon Splat Pack	["DOSBOX/dosbox.exe" -conf dosboxCARSPLAT.conf -noconsole -c "exit"]
    - Too slow without 3DFX support
        * Not so bad with some tweaks (including frameskip=1)
    - Sometimes crashes on exit

dosboxCARMA.conf:

    [dosbox]
    memsize=63
    [cpu]
    core=dynamic
    cputype=auto
    cycles=max
    [mixer]
    rate=44100
    blocksize=1024
    prebuffer=240
    [sblaster]
    sbtype=sb16
    sbbase=220
    irq=5
    dma=1
    hdma=5
    sbmixer=true
    oplmode=auto
    oplemu=default
    oplrate=44100
    [glide]
    glide=false
    grport=600
    lfb=full
    [IPX]
    Enable=1
    Connection=1
    ipx=true
    [autoexec]
    @echo off
    mount c . -freesize 100000
    imgmount d ".\CARMA\GAME.DAT" -t cdrom -fs iso
    c:
    cd CARMA
    cls
    voodo2c.exe -novoodoo
    exit

dosboxCARMA_client.conf:

    same as dosboxCARMA.conf, but
    [autoexec]
    @echo off
    mount c . -freesize 100000
    imgmount d ".\CARMA\GAME.DAT" -t cdrom -fs iso
    c:
    cd CARMA
    @echo To connect to host, you must know it's IP address. Type CONNSOFT IP_ADDRESS, and hit ENTER.
    @echo i.e. CONNSOFT 123.11.12.13

dosboxCARMA_server.conf:

    same as dosboxCARMA.conf, but
    [autoexec]
    @echo off
    IPXNET STARTSERVER
    mount c . -freesize 100000
    imgmount d ".\CARMA\GAME.DAT" -t cdrom -fs iso
    c:
    cd CARMA
    cls
    voodo2c.exe -novoodoo
    exit

dosboxCARMA3dfx.conf:

    same as dosboxCARMA.conf, but
    [sdl]
    fullscreen=false
    [glide]
    glide=true
    grport=600
    lfb=full
    [autoexec]
    @echo off
    mount c . -freesize 100000
    imgmount d ".\CARMA\GAME.DAT" -t cdrom -fs iso
    c:
    cd CARMA
    cls
    voodo2c.exe -vrush
    exit

dosboxCARMA3dfx_client.conf:

    same as dosboxCARMA3dfx.conf but
    [autoexec]
    @echo off
    mount c . -freesize 100000
    imgmount d ".\CARMA\GAME.DAT" -t cdrom -fs iso
    c:
    cd CARMA
    cls
    @echo To connect to host, you must know it's IP address. Type CONNECT IP_ADDRESS, and hit ENTER.
    @echo i.e. CONNECT 123.11.12.13

dosboxCARMA3dfx_server:

    same as dosboxCARMA3dfx.conf but
    [autoexec]
    @echo off
    IPXNET STARTSERVER
    mount c . -freesize 100000
    imgmount d ".\CARMA\GAME.DAT" -t cdrom -fs iso
    c:
    cd CARMA
    cls
    voodo2c.exe -vrush
    exit

dosboxCARSPLAT.conf:

    same as dosboxCARMA.conf but
    [autoexec]
    @echo off
    mount c . -freesize 100000
    imgmount d ".\CARSPLAT\SPLAT.DAT" -t cdrom -fs iso
    c:
    cls
    cd CARSPLAT
    voodo2c.exe -novoodoo
    exit

dosboxCARSPLAT_client.conf:

    same as dosboxCARSPLAT.conf but
    [autoexec]
    @echo off
    mount c . -freesize 100000
    imgmount d ".\CARSPLAT\SPLAT.DAT" -t cdrom -fs iso
    c:
    cls
    cd CARSPLAT
    @echo To connect to host, you must know it's IP address. Type CONNSOFT IP_ADDRESS, and hit ENTER.
    @echo i.e. CONNSOFT 123.11.12.13

dosboxCARSPLAT_server.conf:

    same as dosboxCARSPLAT.conf but
    [autoexec]
    @echo off
    IPXNET STARTSERVER
    mount c . -freesize 100000
    imgmount d ".\CARSPLAT\SPLAT.DAT" -t cdrom -fs iso
    c:
    cls
    cd CARSPLAT
    voodo2c.exe -novoodoo
    exit

dosboxCARSPLAT3dfx.conf:

    same as dosboxCARSPLAT.conf but
    [sdl]
    fullscreen=false
    [glide]
    glide=true
    grport=600
    lfb=full
    [autoexec]
    @echo off
    mount c . -freesize 100000
    imgmount d ".\CARSPLAT\SPLAT.DAT" -t cdrom -fs iso
    c:
    cls
    cd CARSPLAT
    VOODO2C.EXE -vrush
    exit

dosboxCARSPLAT3dfx_client.conf:

    same as dosboxCARSPLAT3dfx.conf but
    [autoexec]
    @echo off
    mount c . -freesize 100000
    imgmount d ".\CARSPLAT\SPLAT.DAT" -t cdrom -fs iso
    c:
    cls
    cd CARSPLAT
    @echo To connect to host, you must know it's IP address. Type CONNECT IP_ADDRESS, and hit ENTER.
    @echo i.e. CONNECT 123.11.12.13

dosboxCARSPLAT3dfx_server.conf:

    same as dosboxCARSPLAT3dfx.conf but
    [autoexec]
    @echo off
    IPXNET STARTSERVER
    mount c . -freesize 100000
    imgmount d ".\CARSPLAT\SPLAT.DAT" -t cdrom -fs iso
    c:
    cls
    cd CARSPLAT
    VOODO2C.EXE -vrush
    exit

GOG installer v2

* PlayOnLinux 4.2.2-dev
    - Tested with 1.4-dos_support_0.6
    - Install path GOG Games/Carmageddon/
    - Shortcuts:
        * Carmageddon	["DOSBOX/dosbox.exe" -conf "..\dosboxCARMA.conf" -conf "..\dosboxCARMA_single.conf" -noconsole -c exit]
        * Graphic Mode Setup	["DOSBOX/GOGDOSConfig.exe" GOGCARMAGEDDON]
        * Multiplayer	["DOSBOX/GOGDOSConfig.exe" GOGCARMAGEDDON NET  ]
        * nGlide Settings	["DOSBOX/nglide_config.exe" ]
        * Carmageddon Splat Pack	["DOSBOX/dosbox.exe" -conf "..\dosboxCARSPLAT.conf" -conf "..\dosboxCARSPLAT_single.conf" -noconsole -c exit]
        * Graphic Mode Setup	["DOSBOX/GOGDOSConfig.exe" GOGCARMAGEDDONSPLAT]
        * Multiplayer	["DOSBOX/GOGDOSConfig.exe" GOGCARMAGEDDONSPLAT NET  ]
        * nGlide Settings	["DOSBOX/nglide_config.exe" ]
    - Car Splat: exitcode != 0 (bad luck?)

dosboxCARMA.conf:

    [dosbox]
    memsize=63
    [cpu]
    core=dynamic
    cputype=auto
    cycles=max
    [mixer]
    rate=44100
    blocksize=1024
    prebuffer=240
    [sblaster]
    sbtype=sb16
    sbbase=220
    irq=5
    dma=1
    hdma=5
    sbmixer=true
    oplmode=auto
    oplemu=default
    oplrate=44100
    [glide]
    glide=false

dosboxCARMA_single.conf:

    [IPX]
    Enable=1
    Connection=1
    ipx=true
    
    [autoexec]
    @echo off
    cls
    mount c ".." -freesize 100000
    imgmount d "..\CARMA\GAME.DAT" -t cdrom -fs iso
    c:
    cd CARMA
    cls
    
    @ECHO ESC[40;1m
    @ECHO  ----------------------------
    @ECHO  Carmageddon
    @ECHO  ----------------------------
    @ECHO     *SINGLE PLAYER*  
    @ECHO on
    @ECHO off
    @ECHO  1) Carmageddon 3DFX        
    @ECHO  2) Carmageddon
    @ECHO on
    @ECHO off   
    @ECHO  ----------------------------
    @ECHO  3) exit program             
    @ECHO  ----------------------------
    @ECHO ESC[0m
    @ECHO on 
    @choice /c123 /s Which version do you want to play? [1-3]: /n
    
    if errorlevel 3 goto exit
    if errorlevel 2 goto car
    if errorlevel 1 goto car3dfx
    
    :car3dfx
    cls
    CONFIG -set "glide=true"
    CONFIG -set "grport=600"
    CONFIG -set "lfb=full"
    cls
    3dfx.exe
    exit
    
    :car
    cls
    voodo2c.exe -novoodoo
    cls
    exit
    
    :exit
    exit

dosboxCARMA_client.conf:

    [IPX]
    Enable=1
    Connection=1
    ipx=true
    
    [autoexec]
    @echo off
    cls
    mount c ".." -freesize 100000
    imgmount d "..\CARMA\GAME.DAT" -t cdrom -fs iso
    c:
    cd CARMA
    IPXNET CONNECT 127.0.0.1
    cls
    @ECHO ESC[40;1m
    @ECHO  ----------------------------
    @ECHO  Carmageddon
    @ECHO  ----------------------------
    @ECHO     *MULTIPLAYER - CLIENT*  
    @ECHO on
    @ECHO off
    @ECHO  1) Carmageddon 3DFX        
    @ECHO  2) Carmageddon
    @ECHO on
    @ECHO off   
    @ECHO  ----------------------------
    @ECHO  3) exit program             
    @ECHO  ----------------------------
    @ECHO ESC[0m
    @ECHO on 
    @choice /c123 /s Which version do you want to play? [1-3]: /n
    
    if errorlevel 3 goto exit
    if errorlevel 2 goto car
    if errorlevel 1 goto car3dfx
    
    :car3dfx
    cls
    CONFIG -set "glide=true"
    CONFIG -set "grport=600"
    CONFIG -set "lfb=full"
    cls
    3dfx.exe
    cls
    exit
    
    :car
    cls
    voodo2c.exe -novoodoo
    cls
    exit
    
    :exit
    exit

dosboxCARMA_server.conf:

    [IPX]
    Enable=1
    Connection=1
    ipx=true
    
    [autoexec]
    @echo off
    cls
    mount c ".." -freesize 100000
    imgmount d "..\CARMA\GAME.DAT" -t cdrom -fs iso
    c:
    cd CARMA
    IPXNET STARTSERVER
    cls
    @ECHO ESC[40;1m
    @ECHO  ----------------------------
    @ECHO  Carmageddon
    @ECHO  ----------------------------
    @ECHO     *MULTIPLAYER - HOST*  
    @ECHO on
    @ECHO off
    @ECHO  1) Carmageddon 3DFX        
    @ECHO  2) Carmageddon
    @ECHO on
    @ECHO off   
    @ECHO  ----------------------------
    @ECHO  3) exit program             
    @ECHO  ----------------------------
    @ECHO ESC[0m
    @ECHO on 
    @choice /c123 /s Which version do you want to play? [1-3]: /n
    
    if errorlevel 3 goto exit
    if errorlevel 2 goto car
    if errorlevel 1 goto car3dfx
    
    :car3dfx
    cls
    CONFIG -set "glide=true"
    CONFIG -set "grport=600"
    CONFIG -set "lfb=full"
    cls
    3dfx.exe
    cls
    exit
    
    :car
    cls
    voodo2c.exe -novoodoo
    cls
    exit
    
    :exit
    exit

dosboxCARSPLAT.conf:

    [dosbox]
    memsize=63
    [cpu]
    core=dynamic
    cputype=auto
    cycles=max
    [mixer]
    rate=44100
    blocksize=1024
    prebuffer=240
    [sblaster]
    sbtype=sb16
    sbbase=220
    irq=5
    dma=1
    hdma=5
    sbmixer=true
    oplmode=auto
    oplemu=default
    oplrate=44100
    [glide]
    glide=false

dosboxCARSPLAT_single.conf:

    [IPX]
    Enable=1
    Connection=1
    ipx=true
    
    [autoexec]
    @echo off
    cls
    mount c ".." -freesize 100000
    imgmount d "..\CARSPLAT\SPLAT.DAT" -t cdrom -fs iso
    cls
    c:
    cd CARSPLAT
    cls
    @ECHO ESC[40;1m
    @ECHO  ----------------------------
    @ECHO  Carmageddon Splat Pack
    @ECHO  ----------------------------
    @ECHO     *SINGLE PLAYER*  
    @ECHO on
    @ECHO off
    @ECHO  1) Splat Pack 3DFX        
    @ECHO  2) Splat Pack
    @ECHO on
    @ECHO off   
    @ECHO  ----------------------------
    @ECHO  3) exit program             
    @ECHO  ----------------------------
    @ECHO ESC[0m
    @ECHO on 
    @choice /c123 /s Which version do you want to play? [1-3]: /n
    
    if errorlevel 3 goto exit
    if errorlevel 2 goto spl
    if errorlevel 1 goto spl3dfx
    
    :spl3dfx
    cls
    CONFIG -set "glide=true"
    CONFIG -set "grport=600"
    CONFIG -set "lfb=full"
    cls
    carmav.exe
    cls
    exit
    
    :spl
    cls
    voodo2c.exe -novoodoo
    cls
    exit
    
    :exit
    exit

dosboxCARSPLAT_client.conf:

    [IPX]
    Enable=1
    Connection=1
    ipx=true
    
    [autoexec]
    @echo off
    cls
    mount c ".." -freesize 100000
    imgmount d "..\CARSPLAT\SPLAT.DAT" -t cdrom -fs iso
    cls
    c:
    cd CARSPLAT
    IPXNET CONNECT 127.0.0.1
    cls
    @ECHO ESC[40;1m
    @ECHO  ----------------------------
    @ECHO  Carmageddon Splat Pack
    @ECHO  ----------------------------
    @ECHO     *MULTIPLAYER - CLIENT*  
    @ECHO on
    @ECHO off
    @ECHO  1) Splat Pack 3DFX        
    @ECHO  2) Splat Pack
    @ECHO on
    @ECHO off   
    @ECHO  ----------------------------
    @ECHO  3) exit program             
    @ECHO  ----------------------------
    @ECHO ESC[0m
    @ECHO on 
    @choice /c123 /s Which version do you want to play? [1-3]: /n
    
    if errorlevel 3 goto exit
    if errorlevel 2 goto spl
    if errorlevel 1 goto spl3dfx
    
    :spl3dfx
    cls
    CONFIG -set "glide=true"
    CONFIG -set "grport=600"
    CONFIG -set "lfb=full"
    cls
    carmav.exe
    cls
    exit
    
    :spl
    cls
    voodo2c.exe -novoodoo
    cls
    exit
    
    :exit
    exit

dosboxCARSPLAT_server.conf:

    [IPX]
    Enable=1
    Connection=1
    ipx=true
    
    [autoexec]
    @echo off
    cls
    mount c ".." -freesize 100000
    imgmount d "..\CARSPLAT\SPLAT.DAT" -t cdrom -fs iso
    cls
    c:
    cd CARSPLAT
    IPXNET STARTSERVER
    cls
    @ECHO ESC[40;1m
    @ECHO  ----------------------------
    @ECHO  Carmageddon Splat Pack
    @ECHO  ----------------------------
    @ECHO     *MULTIPLAYER - HOST*  
    @ECHO on
    @ECHO off
    @ECHO  1) Splat Pack 3DFX        
    @ECHO  2) Splat Pack
    @ECHO on
    @ECHO off   
    @ECHO  ----------------------------
    @ECHO  3) exit program             
    @ECHO  ----------------------------
    @ECHO ESC[0m
    @ECHO on 
    @choice /c123 /s Which version do you want to play? [1-3]: /n
    
    if errorlevel 3 goto exit
    if errorlevel 2 goto spl
    if errorlevel 1 goto spl3dfx
    
    :spl3dfx
    cls
    CONFIG -set "glide=true"
    CONFIG -set "grport=600"
    CONFIG -set "lfb=full"
    cls
    carmav.exe
    cls
    exit
    
    :spl
    cls
    voodo2c.exe -novoodoo
    cls
    exit
    
    :exit
    exit
