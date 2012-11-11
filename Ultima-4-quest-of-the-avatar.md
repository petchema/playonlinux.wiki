(DOSBox)

* http://www.moongates.com/u4/upgrade/upgrade.htm
* http://xu4.sourceforge.net/
* PlayOnLinux 4.1.2-dev
    - Tested with 1.4-dos_support_0.4
    - Install path Program Files/GOG.com/Ultima 4/
    - Shortcuts:
        * Readme	["readme.rtf" ]
        * Manual	["manual.pdf" ]
        * Graphic mode setup	["Graphic mode setup.exe" GOGULTIMA4FREE]
        * Ultima 4 - Quest of the Avatar	["DOSBOX/dosbox.exe" -conf dosboxULTIMA4F.conf -noconsole -c "exit"]

dosboxULTIMA4F.conf:

    [cpu]
    core=auto
    cycles=500
    [sblaster]
    sbtype=sbpro1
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
    cls
    c:
    ultima.com
    exit

GOG Installer v2

* PlayOnLinux 4.1.9-dev
    - Tested with With 1.4-dos_support_0.6
    - Install path GOG Games/Ultima 4 - Quest of the Avatar/
    - Shortcuts:
        * Graphic Mode Setup	["DOSBOX/GOGDOSConfig.exe" GOGULTIMA4FREE]
        * Readme	["readme.rtf" ]
        * Manual	["manual.pdf" ]
