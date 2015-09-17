* PlayOnLinux 4.1.2-dev
    - Tested with Wine 1.5.5
    - Install path Program Files/GOG.com/Desperados Wanted Dead or Alive/
    - Shortcuts:
        * Readme	["readme.txt" ]
        * Manual	["Manual.pdf" ]
        * Desperados Wanted Dead or Alive	["Game/game.exe" ]
    - "ADPCM sound codec is missing !" 
        * Known lack of msacm32.dll: http://bugs.winehq.org/show_bug.cgi?id=8653
        * tried with native lib for testing
    - Other issue to check: http://bugs.winehq.org/show_bug.cgi?id=26875
        * Supposed to be fixed now!
    - Single Gold rating: http://appdb.winehq.org/objectManager.php?sClass=version&iId=2344&iTestingId=71046
        * Talks about patch v1.01 http://www.spellbound.de/front_content.php?idcat=17&cat_2=&cat[2]=6&sblinkid=5
        * Applying patch breaks GoG nocd changes
        * Binary diff is small, most probably the no-cd only: GOG version is probably already 1.01
    - Some texts are rendered "hollow": key settings, ingame tips
    - Map lack background
* PlayOnLinux 4.1.8-dev
    - Tested with Wine 1.5.12
    - Same "hollow" issues
        * Tried (re)installing vcrun2008 before/after game (thinking about Torchlight fix), but no change

