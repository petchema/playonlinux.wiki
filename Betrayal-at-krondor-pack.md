* Shortcuts:
    - Betrayal at Krondor                      [DOSBOX\dosbox.exe -conf dosboxBAK.conf -noconsole -c "exit"]
    - Betrayal at Krondor - Graphic Mode Setup ["Graphic mode setup.exe" GOGBAK]
    - Betrayal at Krondor - Manual             [Betrayal at Krondor\Manual.pdf]
    - Betrayal at Krondor - Readme             [Betrayal at Krondor\README.txt]
    - Betrayal in Antara                       [ANTARAR.EXE]
    - Betrayal in Antara - Manual              [Betrayal in Antara\Manual.pdf]
    - Betrayal in Antara - Readme              [Betrayal in Antara\README.TXT]

dosboxBAK.conf:

    [dosbox]
    memsize=8
    [cpu]
    core=auto
    cycles=max
    [autoexec]
    @ECHO OFF
    mount C "."
    imgmount d "bak.inst" -t iso -fs iso
    c:
    cls
    KRONDOR.EXE 
    exit
