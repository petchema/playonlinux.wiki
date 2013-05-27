* PlayOnLinux 4.2.2-dev
    - Tested with 1.4-dos_support_0.6
    - Install path GOG Games/Quest for Glory Pack/
    - Shortcuts:
        * Quest for Glory	["DOSBOX/DOSBox.exe" -conf "..\Quest for Glory 1 EGA\dosboxQG1EGA.conf" -conf "..\Quest for Glory 1 EGA\dosboxQG1EGA_single.conf" -noconsole -c exit]
        * Graphic Mode Setup	["DOSBOX/GOGDOSConfig.exe" GOGQUESTFORGLORY1EGA]
        * Manual	["Quest for Glory 1 EGA/Quest for Glory 1 - manual.pdf" ]
        * Quest for Glory (VGA Remake)	["DOSBOX/DOSBox.exe" -conf "..\Quest for Glory 1 VGA\dosboxQG1VGA.conf" -conf "..\Quest for Glory 1 VGA\dosboxQG1VGA_single.conf" -noconsole -c exit]
        * Graphic Mode Setup	["DOSBOX/GOGDOSConfig.exe" GOGQUESTFORGLORY1VGA]
        * Manual	["Quest for Glory 1 VGA/Quest for Glory 1 - manual.pdf" ]
        * Quest for Glory 2	["DOSBOX/DOSBox.exe" -conf "..\Quest for Glory 2\dosboxQG2.conf" -conf "..\Quest for Glory 2\dosboxQG2_single.conf" -noconsole -c exit]
        * Graphic Mode Setup	["DOSBOX/GOGDOSConfig.exe" GOGQUESTFORGLORY2]
        * Manual	["Quest for Glory 2/Quest for Glory 2 - manual.pdf" ]
        * Quest for Glory 3	["DOSBOX/DOSBox.exe" -conf "..\Quest for Glory 3\dosboxQG3.conf" -conf "..\Quest for Glory 3\dosboxQG3_single.conf" -noconsole -c exit]
        * Graphic Mode Setup	["DOSBOX/GOGDOSConfig.exe" GOGQUESTFORGLORY3]
        * Manual	["Quest for Glory 3/Quest for Glory 3 - manual.pdf" ]
        * Quest for Glory 4	["DOSBOX/DOSBox.exe" -conf "..\Quest for Glory 4\dosboxQG4.conf" -conf "..\Quest for Glory 4\dosboxQG4_single.conf" -noconsole -c exit]
        * Graphic Mode Setup	["DOSBOX/GOGDOSConfig.exe" GOGQUESTFORGLORY4]
        * Manual	["Quest for Glory 4/Quest for Glory 4 - manual.pdf" ]
        * Quest for Glory 5	["Quest for Glory 5/QfG5.exe" ]
        * Manual	["Quest for Glory 5/Quest for Glory 5 - manual.pdf" ]
    - Icons http://sierrahelp.com/Misc/Icons-Cursors.html

dosboxQG1EGA.conf:

    [dosbox]
    memsize=16
    [cpu]
    core=normal
    cputype=auto
    cycles=fixed 10000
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

dosboxQG1EGA_single.conf:

    [ipx]
    ipx=false
    [autoexec]
    @echo off
    mount C "..\Quest for Glory 1 EGA"
    c:
    cls
    SCIV.EXE
    cls
    exit

dosboxQG1VGA.conf:

    same

dosboxQG1VGA_single.conf:

    [ipx]
    ipx=false
    [autoexec]
    @echo off
    mount C "..\Quest for Glory 1 VGA"
    c:
    cls
    SCIDHUV.exe
    cls
    exit

dosboxQG2.conf:

    same

dosboxQG2_single.conf:

    [ipx]
    ipx=false
    [autoexec]
    @echo off
    mount C "..\Quest for Glory 2"
    c:
    cls
    SCIV.EXE
    cls
    exit

dosboxQG3.conf:

    same

dosboxQG3_single.conf:

    [ipx]
    ipx=false
    [autoexec]
    @echo off
    mount C "..\Quest for Glory 3"
    c:
    cls
    SIERRA.EXE
    cls
    exit

dosboxQG4.conf:

    same

dosboxQG4_single.conf:

    [ipx]
    ipx=false
    [autoexec]
    @echo off
    mount C "..\Quest for Glory 4"
    c:
    cls
    SIERRA.EXE
    cls
    exit
