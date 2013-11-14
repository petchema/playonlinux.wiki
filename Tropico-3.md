GOG installer v2

* PlayOnLinux 4.2.2-dev
    - Tested with Wine 14.4.1
    - Install path GOG Games/Tropico 3 GOLD/
    - Shortcuts:
        * Tropico 3 Gold	["tropico3.exe" ]
        * Manual	["Manual.pdf" ]
        * Language Setup	["Language.exe" ]
    - Set both manual and game language ourselves?

Registry:

    -[Software\\Haemimont Games\\Tropico3]
    +[Software\\Haemimont Games\\Tropico3]
     "AppName"="Tropico 3"
    -"Language"="English"
    +"Language"="French"
     "Path"="C:\\GOG Games\\Tropico 3 GOLD\\"
     "Version"="2.01.475"
