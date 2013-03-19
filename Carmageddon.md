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
