* PlayOnLinux 4.1.4-dev
    - Tested with Wine 1.5.5
    - Install path Program Files/GOG.com/Wing Commander IV/
    - Shortcuts:
        * Manual	["Manual.pdf" ]
        * Playguide	["Playguide.pdf" ]
        * Wing Commander IV	["wc4dvd.exe" ]
    - Blocks when trying to play intro video
        - known issue http://bugs.winehq.org/show_bug.cgi?id=30366
        - seems to have to do with {B87BEB7B-8D29-423f-AE4D-6582C10175AC} not being found
        - http://social.msdn.microsoft.com/Forums/en-US/windowsdirectshowdevelopment/thread/0415e24e-47e3-4782-8ae2-62c194e48414/
        - Installing native quartz (and wmp9?) changes the message to err:ddraw:ddraw7_QueryInterface (0x163ce0)->({aca12120-3356-11d1-8fcf-00c04fc29b4e}, 0x15a8c0): No interface found
* PlayOnLinux 4.1.10-dev
    - Tested with Wine 1.5.24
    - Install path GOG Games/Wing Commander IV/
    - Shortcuts:
        * Wing Commander IV     ["wc4dvd.exe" ]
        * Manual        ["Manual.pdf" ]
        * Playguide     ["Playguide.pdf" ]
    - No real change
