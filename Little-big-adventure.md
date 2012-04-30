* COG10:
    - Installs ok, creates shortcuts:
        * Little Big Adventure [DOSBOX\DOSBox.exe -conf dosboxLBA.conf -noconsole -c "exit"]
        * Graphic Mode Setup   [Graphic mode setup.exe GOGLBA]
        * Language Setup       [Language.exe]
        * Manual               [manual.pdf]
        * Readme               [README.TXT]

dosboxLBA.conf:

    [dosbox]
    memsize=30
    [cpu]
    core=auto
    cputype=486_slow
    cycles=80000
    [mixer]
    prebuffer=240
    [joystick]
    joysticktype=auto
    timed=true
    buttonswap=true
    [autoexec]
    @echo off
    mount C .
    imgmount d "LBA.DAT" -t iso
    c:
    cls
    mixer cdaudio 50:50
    RELENT.EXE
    exit
