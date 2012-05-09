* PlayOnLinux 4.0.19-dev
    - Tested with 1.4-dos_support_0.4
    - Directory Program Files/GOG.com/Might & Magic VI Limited Edition
    - Shortcuts:
        * Manual	["Might and Magic 1 - Book I/Manual.pdf" ]
        * Readme	["Might and Magic 1 - Book I/Readme.txt" ]
        * Might and Magic 1 - Book I	["DOSBOX/dosbox.exe" -conf dosboxMM1.conf -noconsole -c "exit"]
        * Manual	["Might and Magic 2 - Gates to Another World/Manual.pdf" ]
        * Might and Magic 2 - Gates to Another World	["DOSBOX/dosbox.exe" -conf dosboxMM2.conf -noconsole -c "exit"]
        * Manual	["Might and Magic 3 - Isles of Terra/Manual.pdf" ]
        * Password reference card	["Might and Magic 3 - Isles of Terra/keys_3_5.pdf" ]
        * Might and Magic 3 - Isles of Terra	["DOSBOX/dosbox.exe" -conf dosboxMM3.conf -noconsole -c "exit"]
        * Manual	["Might and Magic 4-5 -  World of Xeen/Manual_world_of_xeen.pdf" ]
        * Password reference card	["Might and Magic 4-5 -  World of Xeen/keys_3_5.pdf" ]
        * Might and Magic 4-5 - World of Xeen	["DOSBOX/dosbox.exe" -conf dosboxMM4-5.conf -noconsole -c "exit"]
        * Manual	["Might and Magic - Swords of Xeen/Manual_Swords_of_Xeen.PDF" ]
        * Might and Magic - Swords of Xeen	["DOSBOX/dosbox.exe" -conf dosboxMM5a.conf -noconsole -c "exit"]
        * Manual	["Might and Magic 6 - The Mandate of Heaven/Manual.pdf" ]
        * Readme	["Might and Magic 6 - The Mandate of Heaven/Readme.txt" ]
        * Might and Magic 6 - The Mandate of Heaven	["Might and Magic 6 - The Mandate of Heaven/MM6.exe" ]

dosboxMM1.conf:

    [dosbox]
    memsize=16
    [cpu]
    core=auto
    cycles=2000
    [IPX]
    Enable=1
    Connection=1
    ipx=true
    [autoexec]
    @ECHO OFF
    mount C "."
    c:
    cls
    mm.exe
    exit

dosboxMM2.conf:

    [dosbox]
    memsize=16
    [cpu]
    core=auto
    cycles=8000
    [IPX]
    Enable=1
    Connection=1
    ipx=true
    [autoexec]
    @ECHO OFF
    mount C "."
    c:
    cls
    loadfix -4 mm2.exe
    exit

dosboxMM3.conf:

    [dosbox]
    memsize=16
    [cpu]
    core=auto
    cycles=8000
    [IPX]
    Enable=1
    Connection=1
    ipx=true
    [autoexec]
    @ECHO OFF
    mount C "."
    c:
    cls
    mm3.com
    exit

dosboxMM4-5.conf:

    [dosbox]
    memsize=16
    [cpu]
    core=auto
    cycles=max
    [IPX]
    Enable=1
    Connection=1
    ipx=true
    [autoexec]
    @ECHO OFF
    mount C "."
    c:
    cls
    xeen.exe
    exit

dosboxMM5a.conf:

    [dosbox]
    memsize=16
    [cpu]
    core=auto
    cycles=max
    [IPX]
    Enable=1
    Connection=1
    ipx=true
    [autoexec]
    @ECHO OFF
    mount C "."
    c:
    cls
    swords.exe
    exit
