(DOSBox)
* PlayOnLinux 4.1.4-dev
    - Tested with 1.4-dos_suppport_0.5
    - Install path Program Files/GOG.com/Ultima Underworld 1 and 2/
    - Shortcuts:
        * Manual	["Ultima_Underworld-Manual.pdf" ]
        * Graphic mode setup	["Graphic mode setup.exe" GOGULTIMAUNDERWORLD1]
        * Ultima Underworld 1	["DOSBOX/DOSBox.exe" -conf dosboxULTIMA1.conf -noconsole -c "exit"]
        * Manual	["Ultima_Underworld_II-Manual.pdf" ]
        * Graphic mode setup	["Graphic mode setup.exe" GOGULTIMAUNDERWORLD2]
        * Ultima Underworld 2	["DOSBOX/DOSBox.exe" -conf dosboxULTIMA2.conf -noconsole -c "exit"]

dosboxULTIMA1.conf:

    [dosbox]
    memsize=16
    [cpu]
    core=auto
    cycles=max
    [mixer]
    rate=22050
    blocksize=2048
    prebuffer=10
    [sblaster]
    sbtype=sbpro1
    sbbase=220
    irq=7
    dma=1
    hdma=5
    mixer=true
    oplmode=auto
    oplrate=22050
    [autoexec]
    mount C "."
    imgmount d "game.gog" -t iso -fs iso
    cls
    d:
    uw.bat
    exit

dosboxULTIMA2.conf:

    same, but
    [autoexec]
    mount C "."
    imgmount d "game.gog" -t iso -fs iso
    cls
    d:
    uw2.bat
    exit
