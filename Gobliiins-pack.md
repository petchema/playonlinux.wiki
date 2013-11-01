(ScummVM)

* PlayOnLinux 4.1.2-dev
    - Tested with 1.4-dos_support_0.4
    - Install path Program Files/GOG.com/Gobliiins Pack/
    - Shortcuts:
        * Manual	["Gobliiins1/Manual.pdf" ]
        * Gobliiins	["ScummVM/scummvm.exe" -c "C:\Program Files\GOG.com\Gobliiins Pack\Gobliiins1\gobliiins1.ini" gobliiins1]
        * Gobliiins (Floppy Verion)	["ScummVM/scummvm.exe" -c "C:\Program Files\GOG.com\Gobliiins Pack\Gobliiins1 Floppy\gobliiins1FDD.ini" gobliiins1FDD]
        * Manual	["Gobliins2/Manual.pdf" ]
        * Gobliins 2 - Prince Buffoon	["ScummVM/scummvm.exe" -c "C:\Program Files\GOG.com\Gobliiins Pack\Gobliins2\gobliins2.ini" gobliins2]
        * Gobliins 2 - Prince Buffoon (Floppy Verion)	["ScummVM/scummvm.exe" -c "C:\Program Files\GOG.com\Gobliiins Pack\Gobliins2 Floppy\gobliins2FDD.ini" gobliins2FDD]
        * Manual	["Goblins3/Manual.pdf" ]
        * Goblins Quest 3	["ScummVM/scummvm.exe" -c "C:\Program Files\GOG.com\Gobliiins Pack\Goblins3\goblins3.ini" goblins3]
        * Goblins Quest 3 (Floppy Verion)	["ScummVM/scummvm.exe" -c "C:\Program Files\GOG.com\Gobliiins Pack\Goblins3 Floppy\goblins3FDD.ini" goblins3FDD]

gobliiins1.ini:

    [Gobliiins1]
    platform=pc
    gameid=gob
    description=Gobliiins CD (v1.02/DOS/English (US))
    language=us
    path=C:\Program Files\GOG.com\Gobliiins Pack\Gobliiins1\
    guioptions=sndNoSubs sndNoSpeech launchNoLoad
    savepath=C:\Program Files\GOG.com\Gobliiins Pack\Gobliiins1\

gobliiins1FDD.ini:

    [Gobliiins1fdd]
    platform=pc
    gameid=gob
    description=Gobliiins (VGA/DOS)
    language=us
    path=C:\Program Files\GOG.com\Gobliiins Pack\Gobliiins1 Floppy\
    guioptions=sndNoSubs sndNoSpeech launchNoLoad
    savepath=C:\Program Files\GOG.com\Gobliiins Pack\Gobliiins1 Floppy\

gobliins2.ini:

    [gobliins2]
    platform=pc
    gameid=gob
    description=Gobliins 2 CD (v1.02/DOS/English)
    language=en
    path=C:\Program Files\GOG.com\Gobliiins Pack\Gobliins2\
    savepath=C:\Program Files\GOG.com\Gobliiins Pack\Gobliins2\

gobliins2FDD.ini:

    [gobliins2fdd]
    platform=pc
    gameid=gob
    description=Gobliins 2 (DOS/English (GB))
    language=gb
    path=C:\Program Files\GOG.com\Gobliiins Pack\Gobliins2 Floppy\
    savepath=C:\Program Files\GOG.com\Gobliiins Pack\Gobliins2 Floppy\

Goblins3.ini:

    [Goblins3]
    platform=pc
    gameid=gob
    description=Goblins Quest 3 CD (v1.02/DOS/English)
    language=en
    path=C:\Program Files\GOG.com\Gobliiins Pack\Goblins3\
    guioptions=sndNoSubs sndNoSpeech launchNoLoad
    savepath=C:\Program Files\GOG.com\Gobliiins Pack\Goblins3\

Goblins3FDD.ini:

    [Goblins3fdd]
    platform=pc
    gameid=gob
    description=Goblins Quest 3 (DOS/English (GB))
    language=gb
    path=C:\Program Files\GOG.com\Gobliiins Pack\Goblins3 Floppy\
    guioptions=sndNoSubs sndNoSpeech launchNoLoad
    savepath=C:\Program Files\GOG.com\Gobliiins Pack\Goblins3 Floppy\

GOG installer v2

* PlayOnLinux 4.2.2-dev
    - Tested with 1.4-scummvm_support
    - Install path GOG Games/Gobliiins Pack/
    - Shortcuts:
        * Gobliiins	["ScummVM/scummvm.exe" -c "C:\GOG Games\Gobliiins Pack\Gobliiins\gobliiins1.ini" gobliiins1]
        * Manual	["Gobliiins/Manual.pdf" ]
        * Gobliins 2 - The Prince Buffoon	["ScummVM/scummvm.exe" -c "C:\GOG Games\Gobliiins Pack\Gobliins 2\gobliins2.ini" gobliins2]
        * Manual	["Gobliins 2/Manual.pdf" ]
        * Goblins Quest 3	["ScummVM/scummvm.exe" -c "C:\GOG Games\Gobliiins Pack\Goblins 3\goblins3.ini" goblins3]
        * Manual	["Goblins 3/Manual.pdf" ]

gobliiins1.ini:

    [scummvm]
    mute=false
    speech_volume=192
    native_mt32=false
    midi_gain=100
    talkspeed=60
    subtitles=true
    multi_midi=false
    fullscreen=true
    sfx_volume=192
    music_volume=192
    speech_mute=false
    music_driver=auto
    opl_driver=auto
    aspect_ratio=true
    versioninfo=1.0.0
    autosave_period=300
    enable_gs=false
    themepath=C:\GOG Games\Gobliiins Pack\ScummVM\
    [Gobliiins1]
    platform=pc
    gameid=gob
    description=Gobliiins CD (v1.02/DOS/English (US))
    language=us
    path=C:\GOG Games\Gobliiins Pack\Gobliiins\
    guioptions=sndNoSubs sndNoSpeech launchNoLoad
    savepath=C:\GOG Games\Gobliiins Pack\Gobliiins\

gobliins2.ini:

    [scummvm]
    autosave_period=300
    mute=false
    speech_volume=192
    native_mt32=false
    midi_gain=100
    talkspeed=60
    subtitles=true
    multi_midi=false
    fullscreen=true
    themepath=C:\GOG Games\Gobliiins Pack\ScummVM\
    sfx_volume=192
    music_volume=192
    speech_mute=false
    lastselectedgame=gobliins2
    music_driver=auto
    opl_driver=auto
    aspect_ratio=true
    versioninfo=1.0.0
    gui_theme=scummmodern
    enable_gs=false
    [gobliins2]
    platform=pc
    gameid=gob
    description=Gobliins 2 CD (v1.02/DOS/English)
    language=en
    path=C:\GOG Games\Gobliiins Pack\Gobliins 2\
    savepath=C:\GOG Games\Gobliiins Pack\Gobliins 2\

goblins3.ini:

    [scummvm]
    mute=false
    speech_volume=192
    native_mt32=false
    midi_gain=100
    talkspeed=60
    subtitles=true
    multi_midi=false
    fullscreen=true
    sfx_volume=192
    music_volume=192
    speech_mute=false
    music_driver=auto
    opl_driver=auto
    aspect_ratio=true
    versioninfo=1.0.0
    autosave_period=300
    enable_gs=false
    themepath=C:\GOG Games\Gobliiins Pack\ScummVM\
    [Goblins3]
    platform=pc
    gameid=gob
    description=Goblins Quest 3 CD (v1.02/DOS/English)
    language=en
    path=C:\GOG Games\Gobliiins Pack\Goblins 3\
    guioptions=sndNoSubs sndNoSpeech launchNoLoad
    savepath=C:\GOG Games\Gobliiins Pack\Goblins 3\
