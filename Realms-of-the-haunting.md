(DOSBox)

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
