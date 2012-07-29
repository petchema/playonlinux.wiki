(DOSBox)
* PlayOnLinux 4.1.4-dev
    - Tested with 1.4-dos_support_0.5
    - Install path Program Files/GOG.com/Martian Dreams/
    - Shortcuts:
        * Mysteries of the Red Planet - manual	["Mysteries of the Red Planet - manual.pdf" ]
        * Reference Card	["reference card.pdf" ]
        * Use of the Orb of the Moons - manual	["Use of the Orb of the Moons - manual.pdf" ]
        * Secret Answers	["secret answers.txt" ]
        * Graphic mode setup	["Graphic mode setup.exe" GOGMARTIAN]
        * Martian Dreams	["DOSBOX/DOSBox.exe" -conf dosboxMARTIAN.conf -noconsole -c "exit"]

dosboxMARTIAN.conf:

    [dosbox]
    memsize=16
    [cpu]
    core=auto
    cputype=auto
    cycles=auto
    [autoexec]
    @echo off
    mount C .
    c:
    CD MARTIAN
    cls
    MARTIAN.EXE
    exit
