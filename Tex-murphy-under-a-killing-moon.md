* PlayOnLinux 4.0.20-dev
    - Tested with 1.4-dos_support_0.4
    - Install path Program Files/GOG.com/Under a Killing Moon/
        * Readme.txt	["README.TXT" ]
        * Solution	["Solution.pdf" ]
        * Manual	["manual.pdf" ]
        * Graphic mode setup	["Graphic mode setup.exe" GOGTEX3]
        * Under a Killing Moon	["DOSBOX/dosbox.exe" -conf dosboxtex3.conf -noconsole -c "exit"]

dosboxtex3.conf:

    [sdl]
    output=DDraw
    [cpu]
    core=auto
    cycles=max
    [autoexec]
    @ECHO OFF
    mount C "."
    
    imgmount F "UAKM1.GOG" -t iso
    imgmount G "UAKM2.GOG" -t iso
    imgmount H "UAKM3.GOG" -t iso
    imgmount I "UAKM4.GOG" -t iso
    c:
    cls
    tex197.exe
    exit
