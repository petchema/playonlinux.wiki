* PlayOnLinux 4.1.2-dev
    - Tested with Wine 1.3.35, 1.3.36, 1.5.0
    - Install path Program Files/GOG.com/Beyond Good and Evil/
    - Shortcuts:
        * Readme	["readme.txt" ]
        * Manual	["manual.pdf" ]
        * Beyond Good and Evil Settings	["SettingsApplication.exe" ]
        * Beyond Good and Evil	["gogwrap.exe" GOGBEYONDGOODANDEVIL]

    - No matter the Wine version I tried, without native DirectSound (dsound) I get sounds looping forever, which gets on nerves quite efficiently.
        * According to Crossover (http://www.codeweavers.com/compatibility/browse/name/?app_id=3753;tips=1)
this can be fixed by selecting "Built-in Output" in SettingsApplication.exe sound tab. 
        * Then you get desync/delayed/cropped sounds... Giving up for now
* PlayOnLinux 4.1.10-dev
    - Tested with Wine 1.5.5, 1.5.23
    - error message about sdbinst
    - Install path GOG Games/Beyond Good and Evil/
    - Shortcuts:
        * Beyond Good and Evil	["BGE.exe" ]
        * Readme	["readme.txt" ]
        * Manual	["manual.pdf" ]
        * Beyond Good and Evil Settings	["SettingsApplication.exe" ]
    - Same issues with sound, no change