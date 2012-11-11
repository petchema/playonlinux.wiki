* PlayOnLinux
    * Installs ok, but need some tweaking since manual install is not able to
      create shortcuts with arguments.

        ScummVM used; Switching to native version need changing all paths in .ini
        file

* COG 10:
    - Installs ok (ScummVM!), creates shortcuts:
        * Lure of the Tempress [ScummVM\scummvm.exe -c "C:\Program Files\GOG.com\Lure of the Temptress\lure.ini" lure]
        * Manual               [Manual.pdf]
        * Solution             [solution.txt]

lure.ini:

    [lure]
    description=Lure of the Temptress (VGA/DOS/English)
    midi_gain=100
    path=C:\Program Files\GOG.com\Lure of the Temptress\
    aspect_ratio=true
    music_driver=windows
    native_mt32=true
    subtitles=true
    extra=VGA
    platform=pc
    gameid=lure
    language=en
    fullscreen=true
    talkspeed=60
    speech_mute=false
    enable_gs=true
    multi_midi=true
    savepath=C:\Program Files\GOG.com\Lure of the Temptress\

GOG Installer v2

* PlayOnLinux 4.1.9-dev
    - Tested with With 1.4-scummvm_support
    - Install path GOG Games/Lure of the Temptress/
    - Shortcuts:
        * Lure of the Temptress	["ScummVM/scummvm.exe" -c "C:\GOG Games\Lure of the Temptress\lure.ini" lure]
        * Manual	["Manual.pdf" ]
        * Solution	["solution.txt" ]
