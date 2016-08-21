* PlayOnLinux 4.1.3-dev
    - Tested with Wine 1.5.5
    - Install path Program Files/GOG.com/Geneforge/
    - Shortcuts:
        * Manual	["Geneforge/Geneforge Manual.pdf" ]
        * Geneforge	["Geneforge/Geneforge.exe" ]
        * Manual	["Geneforge 2/Geneforge 2 Manual.pdf" ]
        * Geneforge 2	["Geneforge 2/Geneforge 2.exe" ]
        * Manual	["Geneforge 3/Geneforge 3 Manual.pdf" ]
        * Geneforge 3	["Geneforge 3/Geneforge 3.exe" ]
        * Manual	["Geneforge 4/Geneforge 4 Manual.pdf" ]
        * Geneforge 4	["Geneforge 4/Geneforge 4.exe" ]
        * Manual	["Geneforge 5/Geneforge 5 Manual.pdf" ]
        * Geneforge 5	["Geneforge 5/Geneforge 5.exe" ]
    - Mouse capture recommended
        * GrabFullscreen not sufficient
            * Nor DXGrab... :(
                * Ah, MouseWarpOverride=force does the trick
        * MouseWarpOverride?
    - Text clipping http://bugs.winehq.org/show_bug.cgi?id=26365
        - http://www.spiderwebforums.com/forum/ubbthreads.php/ubb/showflat/topic/19457/gonew/1
        - supposed to be fixed in Wine 1.9.17
* PlayOnLinux 4.1.10-dev
    - Tested with Wine 1.5.24
    - Install path GOG Games/Geneforge/
    - Shortcuts:
        * Geneforge	["Geneforge/Geneforge.exe" ]
        * Manual	["Geneforge/Geneforge Manual.pdf" ]
        * Geneforge 2	["Geneforge 2/Geneforge 2.exe" ]
        * Manual	["Geneforge 2/Geneforge 2 Manual.pdf" ]
        * Geneforge 3	["Geneforge 3/Geneforge 3.exe" ]
        * Manual	["Geneforge 3/Geneforge 3 Manual.pdf" ]
        * Geneforge 4	["Geneforge 4/Geneforge 4.exe" ]
        * Manual	["Geneforge 4/Geneforge 4 Manual.pdf" ]
        * Geneforge 5	["Geneforge 5/Geneforge 5.exe" ]
        * Manual	["Geneforge 5/Geneforge 5 Manual.pdf" ]
    - Same text clipping issue
* PlayOnLinux 4.2.5-dev
    - Tested with Wine 1.6.2
    - Text is still being clipped http://bugs.winehq.org/show_bug.cgi?id=26365
        * tested with Wine 1.7.23, no change