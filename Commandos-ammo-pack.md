* PlayOnLinux 4.1.10-dev
    - Tested with 1.5.24
    - Install path Program Files/GOG.com/Commandos Ammo Pack/
    - Shortcuts:
        * Manual	["Manual.pdf" ]
        * Manual Addon	["coman_mp/Manual.pdf" ]
        * Commandos - Behind Enemy Lines	["comandos.exe" ]
        * Dedicated Server	["coman_mp/mpserver.exe" ]
        * Commandos - Beyond The Call Of Duty	["coman_mp/coman_mp.exe" ]
    - Cannot view video tutorials
        * http://bugs.winehq.org/show_bug.cgi?id=26262
        * Tried installing components wmp9, wmp9codecs, ffdshow, devenum, quartz, no go
        * Tried converting videos to mpeg4/mp3 with ffmpeg -i source target, but no change
        * + amstream component: audio + black screen for intro video. Game does no longer start after that
        * worked by converting videos to mpeg2/mp3 using ffmpeg!
        * Disabling Cinepak in ffdshow seems to be a known workaround to get the game to start under Windows... http://forums.steampowered.com/forums/archive/index.php/t-686360.html

GOG installer v2

* PlayOnLinux 4.2.2-dev
    - Tested with Wine 1.4.1
    - Install path GOG Games/Commandos Ammo Pack/
    - Shortcuts:
        * Commandos - Behind Enemy Lines	["Commandos 1/comandos.exe" ]
        * Manual	["Commandos 1/Manual.pdf" ]
        * Commandos - Beyond The Call Of Duty	["Commandos 1 Beyond The Call Of Duty/coman_mp.exe" ]
        * Manual	["Commandos 1 Beyond The Call Of Duty/Manual.pdf" ]
        * Dedicated Server	["Commandos 1 Beyond The Call Of Duty/mpserver.exe" ]
* PlayOnLinux 4.2.3-dev
    - Tested with Wine 1.4.1, 1.5.15, 1.5.17, 1.5.18: ok
    - Tested with Wine 1.5.19, 1.5.22, 1.6, 1.6.2, 1.7.13: crashes in quartz when trying to play tutorials (intro videos are fine)
        * Win98 compatibility: crashes just a little later

