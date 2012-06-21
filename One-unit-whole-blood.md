(DOSBox)
* PlayOnLinux 4.1.2-dev
    - Tested with Wine 1.4-dos_support_0.5
    - Install path Program Files/GOG.com/One Unit Whole Blood/
    - Shortcuts:
        * Manual	["Manual.pdf" ]
        * Readme	["README.TXT" ]
        * Setup	["DOSBOX/dosbox.exe" -conf dosboxBlood_setup.conf -noconsole]
        * Cryptic Passage	["DOSBOX/dosbox.exe" -conf dosboxBlood_addon.conf -noconsole]
        * Start HOST game	["DOSBOX/dosbox.exe" -conf dosboxBlood_server.conf -noconsole]
        * Start CLIENT game	["DOSBOX/dosbox.exe" -conf dosboxBlood_client.conf -noconsole]
        * Graphic mode setup	["Graphic mode setup.exe" GOGONEUNITONEBLOOD]
        * One Unit Whole Blood	["DOSBOX/dosbox.exe" -conf dosboxBlood.conf -noconsole -c "exit"]

dosboxBlood.conf:

    [dosbox]
    memsize=64
    [cpu]
    core=auto
    cycles=max
    [mixer]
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
    [IPX]
    Enable=1
    Connection=1
    ipx=true
    [autoexec]
    @ECHO OFF
    mount C "."
    imgmount D game.inst -t iso
    c:
    cls
    blood.exe
    exit

dosboxBlood_addon.conf:

    same, but
    [autoexec]
    @ECHO OFF
    mount C "."
    imgmount D game.inst -t iso
    c:
    cls
    CRYPTIC.EXE
    exit

dosboxBlood_setup.conf:

    same, but
    [autoexec]
    @ECHO OFF
    mount C "."
    imgmount D game.inst -t iso
    c:
    cls
    setup.exe
    exit

dosboxBlood_client.conf:

    same, but
    [autoexec]
    @ECHO OFF
    mount C "."
    imgmount D game.inst -t iso
    c:
    cls
    @echo To connect to host, you must know it's IP address. Type CONNECT IP_ADDRESS, and hit ENTER.
    @echo i.e. Connect 123.11.12.13

dosboxBlood_server.conf:

    same, but
    [autoexec]
    @ECHO OFF
    mount C "."
    imgmount D game.inst -t iso
    c:
    cls
    IPXNET STARTSERVER
    setup.EXE
    exit
