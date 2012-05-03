* COG 10:
    - Installs ok, creates shortcuts:
        * Theme Hospital     [DOSBOX\DOSBox.exe -conf dosboxTH.conf -noconsole -c "exit"]
        * Graphic Mode Setup ["Graphic mode setup.exe" GOGTHEMEHOSPITAL]
        * Manual             [manual.pdf]
        * Start CLIENT game  [DOSBOX\DOSBox.exe -conf dosboxTH_client.conf]
        * Start HOST game    [DOSBOX\DOSBox.exe -conf dosboxTH_server.conf]

dosboxTH.conf:

    [cpu]
    core=auto
    cputype=auto
    cycles=auto
    [mixer]
    rate=44100
    prebuffer=20
    [sblaster]
    oplmode=auto
    oplemu=default
    oplrate=44100
    [speaker]
    pcrate=44100
    tandyrate=44100
    [IPX]
    Enable=1
    Connection=1
    ipx=true
    [autoexec]
    @echo off
    mount C .
    
    c:
    cls
    HOSPITAL.EXE
    exit
