(DOSBox)

* PlayOnLinux 4.0.20-dev
    - Tested with 1.4-dos_support_0.4
    - Install path Program Files/GOG.com/Realms of Arkania 3/
    - Shortcuts:
        * Manual	["Manual.pdf" ]
        * Readme	["README.TXT" ]
        * Graphic mode setup	["Graphic mode setup.exe" GOGREALMS3]
        * Realms of Arkania 3	["DOSBOX/dosbox.exe" -conf dosboxrealms3.conf -noconsole -c "exit"]

dosboxrealms3.conf:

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
    imgmount d ".\realms3.inst" -t iso -fs iso
    c:
    cls
    RIVA
    exit
