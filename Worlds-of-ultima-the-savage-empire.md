(DOSBox)
* PlayOnLinux 4.1.4-dev
    - Tested with 1.4-dos_support_0.5
    - Install path Program Files/GOG.com/The Savage Empire/
    - Shortcuts:
        * Ultimate Adventures - manual	["Ultimate Adventures - manual.pdf" ]
        * Secret Answers	["secret answers.txt" ]
        * Reference Card	["reference card.pdf" ]
        * Graphic mode setup	["Graphic mode setup.exe" GOGSAVAGE]
        * The Savage Empire	["DOSBOX/DOSBox.exe" -conf dosboxSAVAGE.conf -noconsole -c "exit"]

dosboxSAVAGE.conf:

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
    cd SAVAGE
    cls
    SAVAGE.EXE
    exit
