DOSBox
* PlayOnLinux 4.0.20-dev
    - Tested with 1.4-dos_support_0.4
    - Install path Program Files/GOG.com/Space Quest Collection/
    - Shortcuts:
        * Graphic mode setup	["Graphic mode setup.exe" GOGSQ4]
        * Space Quest 4	["DOSBOX/dosbox.exe" -conf dosboxSQ4.conf -noconsole -c "exit"]
        * Graphic mode setup	["Graphic mode setup.exe" GOGSQ5]
        * Space Quest 5	["DOSBOX/dosbox.exe" -conf dosboxSQ5.conf -noconsole -c "exit"]
        * Graphic mode setup	["Graphic mode setup.exe" GOGSQ6]
        * Space Quest 6	["DOSBOX/dosbox.exe" -conf dosboxSQ6.conf -noconsole -c "exit"]
        * Manual	["manual.pdf" ]
        * Customer Support	["customer_support.htm" ]
        * Readme	["readme.txt" ]

dosboxSQ4.conf:

    [cpu]
    core=simple
    cputype=386_slow
    cycles=auto
    [sblaster]
    sbtype=sb16
    sbbase=220
    irq=7
    dma=1
    hdma=5
    mixer=true
    oplmode=auto
    oplrate=22050
    [autoexec]
    mount C .
    c:
    cls
    sierra
    exit

dosboxSQ5.conf:

    [cpu]
    core=simple
    cputype=386_slow
    cycles=auto
    [sblaster]
    sbtype=sb16
    sbbase=220
    irq=7
    dma=1
    hdma=5
    mixer=true
    oplmode=auto
    oplrate=22050
    [autoexec]
    mount C .
    c:
    cls
    sierra
    exit

dosboxSQ6.conf:

    [cpu]
    core=simple
    cputype=386_slow
    cycles=auto
    [sblaster]
    sbtype=sb16
    sbbase=220
    irq=7
    dma=1
    hdma=5
    mixer=true
    oplmode=auto
    oplrate=22050
    [autoexec]
    mount C .
    c:
    cls
    sierra -o .\resource.cfg
    exit
