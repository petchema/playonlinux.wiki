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

* PlayOnLinux 4.1.10-dev
    - Tested with 1.4-dos_support_0.6
    - Install path GOG Games/Space Quest 4-5-6/
    - Shortcuts:
        * Manual	["manual.pdf" ]
        * Customer Support	["Customer_support.htm" ]
        * Readme	["Readme.txt" ]
        * Space Quest 4 - Roger Wilco and the Time Rippers	["DOSBOX/DOSBox.exe" -conf "..\Space Quest 4\dosboxSQ4.conf" -conf "..\Space Quest 4\dosboxSQ4_single.conf" -noconsole -c exit]
        * Graphic Mode Setup	["DOSBOX/GOGDOSConfig.exe" GOGSQ4]
        * Space Quest 5 - The Next Mutation	["DOSBOX/DOSBox.exe" -conf "..\Space Quest 5\dosboxSQ5.conf" -conf "..\Space Quest 5\dosboxSQ5_single.conf" -noconsole -c exit]
        * Graphic Mode Setup	["DOSBOX/GOGDOSConfig.exe" GOGSQ5]
        * Space Quest 6 - Roger Wilco in the Spinal Frontier	["DOSBOX/DOSBox.exe" -conf "..\Space Quest 6\dosboxSQ6.conf" -conf "..\Space Quest 6\dosboxSQ6_single.conf" -noconsole -c exit]
        * Graphic Mode Setup	["DOSBOX/GOGDOSConfig.exe" GOGSQ6]

dosboxSQ4.conf:

    [dosbox]
    memsize=16
    [cpu]
    core=simple
    cputype=386_slow
    cycles=auto
    [mixer]
    rate=22050
    blocksize=2048
    prebuffer=40
    [sblaster]
    sbtype=sb16
    sbbase=220
    irq=7
    dma=1
    hdma=5
    sbmixer=true
    oplmode=auto
    oplemu=default
    oplrate=22050
    [gus]
    gus=false

dosboxSQ4_single.conf:

    [ipx]
    ipx=false
    [autoexec]
    mount C "..\Space Quest 4"
    c:
    cls
    sierra
    exit

dosboxSQ5.conf:

    [dosbox]
    memsize=16
    [cpu]
    core=simple
    cputype=386_slow
    cycles=auto
    [mixer]
    rate=22050
    blocksize=2048
    prebuffer=40
    [sblaster]
    sbtype=sb16
    sbbase=220
    irq=7
    dma=1
    hdma=5
    sbmixer=true
    oplmode=auto
    oplemu=default
    oplrate=22050
    [gus]
    gus=false

dosboxSQ5_single.conf:

    [ipx]
    ipx=false
    [autoexec]
    mount C "..\Space Quest 5"
    c:
    cls
    sierra
    exit

dosboxSQ6.conf:

    [dosbox]
    memsize=16
    [cpu]
    core=simple
    cputype=386_slow
    cycles=auto
    [mixer]
    rate=22050
    blocksize=2048
    prebuffer=40
    [sblaster]
    sbtype=sb16
    sbbase=220
    irq=7
    dma=1
    hdma=5
    sbmixer=true
    oplmode=auto
    oplemu=default
    oplrate=22050
    [gus]
    gus=false

dosboxSQ6_single.conf:

    [ipx]
    ipx=false
    [autoexec]
    mount C "..\Space Quest 6"
    c:
    cls
    sierra -o .\resource.cfg
    exit
