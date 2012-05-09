(DOSBox)

* PlayOnLinux 4.0.19-dev
    - Tested with 1.4-dos_support_0.4
    - Shortcuts:
        * Stonekeep	     ["DOSBOX/dosbox.exe" -conf dosbox.conf -noconsole -c "exit"]
        * Graphic mode setup ["Graphic mode setup.exe" GOGSTONEKEEP]
        * Manual	     [manual.pdf]
        * Reame              [readme.TXT]

dosbox.conf:

    [dosbox]
    memsize=16
    [cpu]
    core=auto
    cycles=auto
    [autoexec]
    @echo off
    CLS
    mount C .
    imgmount d ".\stonkeep.gog" -t iso -fs iso
    C:
    set dos4gvm=
    CLS
    D:\data\SK.EXE %1
    EXIT
