* PlayOnLinux 4.1.9-dev
    - Tested with Wine 1.5.15
    - crash of regsrv32 during installation, devenum/quartz may need to be installed beforehand
        * worked
    - Install path Program Files/GOG.com/Thief Gold/
    - Shortcuts:
        * Dromed	["DROMED.EXE" ]
        * Thief Gold [no ddfix]	["THIEF_no_ddfix.EXE" ]
        * Manual	["manual.pdf" ]
        * Reference Card	["reference card.pdf" ]
        * Thief Gold	["THIEF.EXE" ]
    - Test with 1.4.1 or even 1.3.37 would be interesting, as 1.5.x was laggy with [Thief 2] (Thief-2-the-metal-age)
        * 1.5.15, 1.4.1: mouse lags terribly on menu (at least)
        * 1.3.37, 1.3.27, 1.3.23, 1.3.18, 1.3.16: almost immediate crash: Unhandled page fault on read access to 0x05614975 at address 0x5b2211 (thread 0009)
        * 1.2.3, 1.3.0, 1.3.12, 1.3.15: when you move the mouse the cursor is responsive but the gears in background just stop... Like some kind of high priority trick
        * change introduced between 1.3.15 and 1.3.16
        * Not fixed by trying to use iv50 package instead of provided Indeo codecs
            - But noDDFIX version works great!
                * ... until it loses mouse pointer and freezes
                * GrabFullScreen=Y didn't work
                * DXGrab=Y worked
                * randomly freezes nonetheless :( Mouse escaping was not the reason, but the consequence for the freeze
                * Randomly freezes with 1.4.1 too
                * With Wine 1.5.15, freezes immediately after entering game
* PlayOnLinux 4.2.2-dev
    - Tested with Wine 1.5.28
    - Barely faster in menus than 1.5.10
    - Require 800x600 resolution? http://www.playonlinux.com/en/issue-2350.html

GOG installer v2
* PlayOnLinux 4.2.2-dev
    - Tested with Wine 1.5.10
    - wine: Unhandled page fault on read access to 0x7da7447d at address 0x7da7447d (thread 002c), starting debugger...
    - Install path GOG Games/Thief GOLD/
    - Shortcuts:
        * Thief Gold	["THIEF_ND.EXE" ]
        * Manual	["manual.pdf" ]
        * Reference Card	["reference card.pdf" ]
        * Dromed	["DROMED.EXE" ]
    - Better video options, I think it looks prettier, but somewhat slow, need experiments
