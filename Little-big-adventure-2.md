(DOSBox)
* PlayOnLinux 4.1.4-dev
    - Tested with 1.4-dos_support_0.5
    - Install path Program Files/GOG.com/Little Big Adventure 2/
    - Shortcuts:
        * Language Setup	["Language.exe" ]
        * Readme	["README.TXT" ]
        * Manual	["manual.pdf" ]
        * Graphic mode setup	["Graphic mode setup.exe" GOGLBA2]
        * Little Big Adventure 2	["DOSBOX/DOSBox.exe" -conf dosboxLBA2.conf -noconsole -c "exit"]

dosboxLBA2.conf:

    [dosbox]
    memsize=30
    [cpu]
    core=auto
    cputype=auto
    cycles=max
    [mixer]
    rate=22050
    blocksize=2048
    prebuffer=240
    [sblaster]
    type=sb16
    base=220
    irq=5
    dma=1
    hdma=5
    mixer=true
    oplmode=auto
    oplrate=22050
    [autoexec]
    @echo off
    mount C .
    imgmount d "LBA2.DAT" -t iso
    c:
    cls
    lba2.EXE
    exit
