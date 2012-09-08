* PlayOnLinux 4.1.4-dev
    - Tested with Wine 1.5.9
    - Install path Program Files/GOG.com/The Witcher 2 Enhanced Edition/
    - Shortcuts:
        * Readme	["readme_EN.rtf" ]
        * Léame	["readme_ES.rtf" ]
        * Leggimi	["readme_IT.rtf" ]
        * Liesmich	["readme_DE.rtf" ]
        * Lisezmoi	["readme_FR.rtf" ]
        * CzytajTo	["readme_PL.rtf" ]
        * Readme [Czech]	["readme_CZ.rtf" ]
        * Olvassel	["readme_HU.rtf" ]
        * Readme [Japanese]	["readme_JP.rtf" ]
        * Readme [Russian]	["readme_RU.rtf" ]
        * Readme [Chinese]	["readme_ZH.rtf" ]
        * Beni Oku	["readme_TR.rtf" ]
        * Manual	["manual_en.pdf" ]
        * Handbuch	["manual_de.pdf" ]
        * Manuel	["manual_fr.pdf" ]
        * Manuale	["manual_it.pdf" ]
        * Manual [Spanish]	["manual_es.pdf" ]
        * Podrêcznik	["manual_pl.pdf" ]
        * Manuál	["manual_cz.pdf" ]
        * Kézikönyv	["manual_hu.pdf" ]
        * Manual [Japanese]	["manual_jp.pdf" ]
        * Manual [Russian]	["manual_ru.pdf" ]
        * Manual [Chinese]	["manual_zh.pdf" ]
        * Kilavuz	["manual_tr.pdf" ]
        * The Witcher 2 - Assassins of Kings Enhanced Edition	["Launcher.exe" ]
    - Launcher.exe crashes (as I understand it needs .NET 4?)
    - witcher2.exe exits immediately
        * Fixed by installing dxfullsetup
            - According to http://appdb.winehq.org/objectManager.php?sClass=version&iId=23492, winetricks d3dcompiler_43 is sufficient?
    - Intro video displays really slowly (like, half speed)
    - Game loading never ends
    - Existing (non-GOG) script
        * uses Wine 1.4
        * use auto arch
        * installs vcrun2010
        * installs dxfullsetup
        * installs dotnet40
        * Disables UseGLSL
        * uses POL_Wine_SetVideoDriver
        * setup Configurator.exe as... configurator
    * PlayOnLinux 4.1.8-dev
        - Tested with Wine 1.5.12
        - Installed patches 3.1 (http://en.thewitcher.com/patch3-1/) and 3.2 (http://en.thewitcher.com/patch3-2/)
        - No change