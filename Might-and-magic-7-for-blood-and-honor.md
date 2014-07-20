* PlayOnLinux 4.1.9-dev
    - Tested with Wine 1.5.15
    - Install path Program Files/GOG.com/Might and Magic VII/
    - Shortcuts:
        * Manual	["MANUAL.PDF" ]
        * Readme	["Readme.txt" ]
        * Map	["MAP.PDF" ]
        * Reference Card	["Reference_card.PDF" ]
        * Options	["MM7Setup.exe" ]
        * Might and Magic VII - For Blood and Honor	["MM7.exe" ]
* PlayOnLinux 4.1.10-dev
    - Tested with Wine 1.4.1
    - Install path GOG Games/Might and Magic VII - For Blood and Honor/
    - Shortcuts:
        * Might and Magic VII - For Blood and Honor	["MM7.exe" ]
        * Readme	["Readme.txt" ]
        * Manual	["MANUAL.PDF" ]
        * Map	["MAP.PDF" ]
        * Reference Card	["Reference_card.PDF" ]
        * Options	["MM7Setup.exe" ]
    - Unhandled exception: unimplemented function msvcp90.dll.??0?$basic_ostringstream@DU?$char_traits@D@std@@V?$allocator@D@2@@std@@QAE@H@Z
        * Damn, I did the same mistake as with M&M8 :(
        * Fixed in Wine 1.5.8
* PlayOnLinux 4.2.4-dev
    - Tested with Wine 1.6.2
    - Install path GOG Games/Might and Magic VII - For Blood and Honor/
    - Shortcuts:
        * Might and Magic VII - For Blood and Honor     ["MM7.exe" ]
        * Readme        ["Readme.txt" ]      
        * Manual        ["MANUAL.PDF" ]      
        * Map   ["MAP.PDF" ]                 
        * Reference Card        ["Reference_card.PDF" ]
        * Options       ["MM7Setup.exe" ]    
    - Trying to start the game windowed, resizes the window then display part of the game screen, not centered
        * 1.5.13: works fine
        * 1.5.14, 1.6.2, 1.7.10: resize, part screen not centered
        * 1.7.11: works fine
