* PlayOnLinux 4.1.10-dev
    - Tested with 1.4-dos_support_0.6
    - Install path Program Files/GOG.com/Pro Pinball - Timeshock/
    - Shortcuts:
        * Readme	["README.TXT" ]
        * Manual	["manual.pdf" ]
        * Tech Manual	["tech_manual.PDF" ]
        * Graphic mode setup	["Graphic mode setup.exe" GOGPPINBALLTIMESHOCK]
        * Pro Pinball - Timeshock!	["DOSBOX/dosbox.exe" -conf dosboxTimeshock.conf -noconsole -c "exit"]

dosboxTimeshock.conf:

    [dosbox]
    memsize=64
    [cpu]
    core=auto
    cycles=max
    [mixer]
    rate=22050
    blocksize=2048
    prebuffer=10
    [sblaster]
    sbtype=sb16
    sbbase=220
    irq=5
    dma=1
    hdma=5
    mixer=true
    oplmode=auto
    oplrate=22050
    [gus]
    gus=false
    [IPX]
    Enable=1
    Connection=1
    ipx=true
    [autoexec]
    @ECHO OFF
    mount C "."
    imgmount d "pptime.inst" -t iso
    c:
    cls
    shock.exe
    exit
