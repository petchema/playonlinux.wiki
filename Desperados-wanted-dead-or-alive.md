* PlayOnLinux 4.1.2-dev
    - Tested with Wine 1.5.4
    - Install path Program Files/GOG.com/Desperados Wanted Dead or Alive/
    - Shortcuts:
        * Readme	["readme.txt" ]
        * Manual	["Manual.pdf" ]
        * Desperados Wanted Dead or Alive	["Game/game.exe" ]
    - "ADPCM sound codec is missing !" 
        * Known lack of msacm32.dll: http://bugs.winehq.org/show_bug.cgi?id=8653
        * tried with native lib for testing
    - Another game that currently crashes with "glibc detected: malloc() corruption" on my Debian Sid...
    - Other issue to check: http://bugs.winehq.org/show_bug.cgi?id=26875
    - Single Gold rating: http://appdb.winehq.org/objectManager.php?sClass=version&iId=2344&iTestingId=71046
        * Talks about patch v1.01 http://www.spellbound.de/front_content.php?idcat=17&cat_2=&cat[2]=6&sblinkid=5
        * Applying patch breaks GoG nocd changes
    - Some texts are rendered "hollow": key settings, ingame tips
    - Map lack background

