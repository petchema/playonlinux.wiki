* PlayOnLinux 4.1.9-dev
    - A non-GOG installer exists http://www.playonlinux.com/en/source-920-Divinity_II__The_Dragon_Knight_Saga.html
        * Wine 1.3.23
        * vcrun2005
        * vcrun2008
        * wmp9
        * wmpcodecs
        * quartz
        * devenum
        * vcrun2008 (just in case? :p)
        * dxfullsetup
        * physx
    - Tested with Wine 1.5.21
    - "Install DirectX 9.0c?" No
    - Install path Program Files/GOG.com/Divinity 2 Developers Cut/
    - Shortcuts:
        * Manual	["manual.pdf" ]
        * Readme	["readme.txt" ]
        * Divinity 2 [Developer Mode]	["bin/Divinity2-debug.exe" ]
        * Divinity 2 Developer's Cut	["bin/Divinity2.exe" ]
        * NVIDIA PhysX Properties	["windows/system32/PhysX.cpl" ]
    - wine: Unhandled page fault on read access to 0x00000008 at address 0x1008605 (thread 0009), starting debugger...
    - install packages vcrun2005, vcrun2008, wmp9, wmpcodecs, quartz, devenum: crash
    - install packages vcrun2005, vcrun2008, wmp9, wmpcodecs, quartz, devenum, dxfullsetup: starts
    - install packages wmp9, wmpcodecs, quartz, devenum, dxfullsetup: starts
    - install packages wmp9, wmpcodecs, quartz, devenum, d3dx9_36: starts
    - install packages wmp9, wmpcodecs, d3dx9_36: stops on a strange house inside picture, with stairs, don't remember seeing it before (or maybe it's normally displayed for a split second?
        * Rendering of the dream house, used for character selection
    - On my hardware, not more than 4~5 fps on lowest settings
    - Problem with climbing, as soon as the ground slope raises, the character hits "invisible walls"; Most effective workaround is the to jump forward
        * Could be because of my low fps, but for now it's a deal breaker, moving to WIP
        * a bit better since I fixed my videocard cooling
        * seems better by enabling "lockstep" mode
        * still, box responsiveness becomes terrible when cpu usage reaches 100%
    - wmp9 package only supports 32bit prefixes