DOSBox

* PlayOnLinux 4.1.1-dev
    - Tested with 1.4-dos_support_0.4
    - Install path Program Files/GOG.com/Gabriel Knight 2/
    - Shortcuts:
        * Manual	["Manual.pdf" ]
        * Readme	["README.txt" ]
        * Graphic mode setup	["Graphic mode setup.exe" GOGGABRIELKNIGHT2]
        * Gabriel Knight 2 - The Beast Within	["DOSBOX/dosbox.exe" -conf dosboxGK2.conf -noconsole -c "exit"]

dosboxGK2.conf:

    [cpu]
    core= normal
    cycles= 10000
    [autoexec]
    cls 
    @ECHO OFF 
    mount C "."
    c:
    cd \
    SIERRA.EXE .\resource.cfg 
    exit
