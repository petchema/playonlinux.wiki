* PlayOnLinux 4.1.2-dev
    - Tested with Wine 1.4
    - Install path Program Files/GOGcom/Sid Meiers Alpha Centauri/
    - Shortcuts:
        * Manual	["Manual.pdf" ]
        * Readme	["readme.txt" ]
        * Sid Meier's Alpha Centauri	["terran.exe" ]
    - Some entries in AppDB suggest using Wine 1.5.4+ for some new features
    - Lots of clicks and looping sounds 
        * http://bugs.winehq.org/show_bug.cgi?id=30811 it affects only music, not what I experienced
        * Resampling everything to 44.1kHz? with for i in *.wav; do sox "$i" temp.wav rate -q 44100 && mv "temp.wav" "$i"; done
            - Improves sound significantly, still sound degrades at times, and some sounds (just spotted voice when you want to quit) play at half rate, 22.05kHz must be hardcoded for those
        * Alpha Centauri.ini
            - eax=0 no change
            - ds3d=0 no change
    - Exitcode 1

