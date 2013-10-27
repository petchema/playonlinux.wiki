* PlayOnLinux:
    - Tested with 1.4
    - Install path Program Files/GOG.com/BloodRayne 1/
    - Shortcuts:
        * Readme	["readme.txt" ]
        * Manual	["manual.pdf" ]
        * BloodRayne 1	["rayne.exe" ]
    - Renamed video/Cutscene.exe to video/Cutscene.disabled to work around the crash of (MPEG) videos playback
        - Videos do not play http://bugs.winehq.org/show_bug.cgi?id=9127
        - to be tested further: native devenum, quartz, disable winegstreamer.dll, install ffdshow with mpeg1 and mpeg2 video decoders enabled); crashed for me (heap corruption)?
    - Need mouse fullscreen grab
    - OpenGL renderer doesn't work; 'export __GL_ExtensionStringVersion=17700' ? http://web.archiveorange.com/archive/v/4bLdgaWPls27itezqYZN
* PlayOnLinux 4.1.4-dev
    - Tested with Wine 1.4, 1.5.8
    - Crashes right away Unhandled page fault on write access to 0x01526000 at address 0x59dd81 (thread 0009)

GOG installer v2

* PlayOnLinux 4.2.2-dev
    - Tested with With 1.5.15
    - Install path GOG Games/BloodRayne/
    - Shortcuts:
        * BloodRayne	["rayne.exe" ]
        * Readme	["readme.txt" ]
        * Manual	["manual.pdf" ]
        * Configuration décodeur audio	["windows/system32/rundll32.exe" ffdshow.ax,configureAudio]
        * Configuration décodeur vidéo	["windows/system32/rundll32.exe" ffdshow.ax,configure]
        * Configuration VFW	["windows/system32/rundll32.exe" ff_vfw.dll,configureVFW]
    - No longer need ffdshow component (installed by GOG now)
    - Wine 1.5.20, 1.5.22, 1.5.31, 1.6, 1.7.4: cutscene.exe crashes upon starting second video
    - Wine 1.5.19: ok