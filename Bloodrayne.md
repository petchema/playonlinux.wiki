* PlayOnLinux:
    - Tested with 1.4, 1.5.8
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

* COG 10:
    - Installs ok, creates shortcuts:
        * BloodRayne 1 [rayne.exe]
        * Manual       [manual.pdf]
        * Readme       [readme.txt]
