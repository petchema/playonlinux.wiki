(DOSBox)

* PlayOnLinux 4.0.18-dev
    - Tested with 1.4-dos_support_0.3
    - Looks for game in C:\ROTH\ and CDROM content in C:\DATA\

* COG10:
    - Installs ok, creates shortcuts:
        * Realms of the Haunting [DOSBOX\DOSBox.exe -conf dosboxROTH.conf -noconsole -c "exit"]
        * Graphic Mode Setup     [Graphic mode setup.exe GOGROTH]
        * Manual                 [Manual.pdf]

    [autoexec]:
    @echo off
    mount C .
    c:
    cd \roth
    cls
    roth @roth.res
    exit
