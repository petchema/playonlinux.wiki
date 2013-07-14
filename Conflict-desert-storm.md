* PlayOnLinux 4.1.9-dev
    - Tested with Wine 1.5.21
    - Install path Program Files/GOG.com/Desert Storm/
    - Shortcuts:
        * Manual	["manual.pdf" ]
        * Conflict - Desert Storm	["DesertStorm.exe" ]

page fault on exit:

    wine: Unhandled page fault on read access to 0x00000004 at address 0x564fa3 (thread 0009), starting debugger...
    Unhandled exception: page fault on read access to 0x00000004 in 32-bit code (0x00564fa3).
    err:dbghelp_msc:codeview_process_info Unknown CODEVIEW signature 85000000 in module L"desertstorm"
    Register dump:
     CS:0023 SS:002b DS:002b ES:002b FS:0063 GS:006b
     EIP:00564fa3 ESP:0033ed0c EBP:0033edb8 EFLAGS:00210202(  R- --  I   - - - )
     EAX:00000001 EBX:7ebdebdc ECX:00000000 EDX:005e6378
     ESI:00000000 EDI:00000000
    Stack dump:
    0x0033ed0c:  01bf6a30 005632b8 005627d7 01bf6a30
    0x0033ed1c:  01bf6a30 0033fe50 005d7399 00000001
    0x0033ed2c:  0045f362 0001005e 00000002 0040cf3c
    0x0033ed3c:  00000002 7ebdebdc 0041140e 0033ee3c
    0x0033ed4c:  0033f54c 0033ef90 7e346f70 0001005e
    0x0033ed5c:  fffffffc 00000000 00000008 0033f3f8
    Backtrace:
    =>0 0x00564fa3 in desertstorm (+0x164fa3) (0x0033edb8)
      1 0x7ebba59c in user32 (+0xaa59b) (0x0033ee08)
      2 0x7ebbb751 CallWindowProcA+0x60() in user32 (0x0033ee58)
      3 0x7e29c0a2 in wined3d (+0x3c0a1) (0x0033eeb8)
      4 0x7e3470c1 in wined3d (+0xe70c0) (0x0033ef18)
      5 0x7ebb8bea WINPROC_wrapper+0x19() in user32 (0x0033ef58)
      6 0x7ebba59c in user32 (+0xaa59b) (0x0033efa8)
      7 0x7ebb95bc in user32 (+0xa95bb) (0x0033f638)
      8 0x7ebbb9be in user32 (+0xab9bd) (0x0033f688)
      9 0x7eb7c4e1 in user32 (+0x6c4e0) (0x0033f6f8)
      10 0x7eb80286 in user32 (+0x70285) (0x0033f778)
      11 0x7eb80799 SendMessageW+0x58() in user32 (0x0033f7c8)
      12 0x7ebac3bb in user32 (+0x9c3ba) (0x0033f838)
      13 0x7ebacbda DestroyWindow+0x279() in user32 (0x0033f888)
      14 0x7eb4357f in user32 (+0x3357e) (0x0033f958)
      15 0x7eb44618 DefWindowProcA+0xc7() in user32 (0x0033f9b8)
      16 0x00411431 in desertstorm (+0x11430) (0x0033fa48)
      17 0x7ebba59c in user32 (+0xaa59b) (0x0033fa98)
      18 0x7ebbb751 CallWindowProcA+0x60() in user32 (0x0033fae8)
      19 0x7e29c0a2 in wined3d (+0x3c0a1) (0x0033fb48)
      20 0x7e3470c1 in wined3d (+0xe70c0) (0x0033fba8)
      21 0x7ebb8bea WINPROC_wrapper+0x19() in user32 (0x0033fbe8)
      22 0x7ebba59c in user32 (+0xaa59b) (0x0033fc38)
      23 0x7ebbb912 in user32 (+0xab911) (0x0033fc88)
      24 0x7eb7ca5e DispatchMessageA+0xad() in user32 (0x0033fd98)
      25 0x00411692 in desertstorm (+0x11691) (0x7eb842f0)
      26 0xfff0e483 (0x04244c8d)
    0x00564fa3: movl	0x4(%esi),%eax
    ...
    Threads:
    process  tid      prio (all id:s are in hex)
    00000008 (D) C:\Program Files\GOG.com\Desert Storm\DesertStorm.exe
    	00000025   15
    	00000024    0
    	00000023    0
    	00000009    0 <==
    0000000e services.exe
    	0000001e    0
    	0000001d    0
    	00000015    0
    	00000010    0
    	0000000f    0
    00000012 winedevice.exe
    	00000020    0
    	00000019    0
    	00000014    0
    	00000013    0
    0000001a plugplay.exe
    	0000001f    0
    	0000001c    0
    	0000001b    0
    00000021 explorer.exe
    	00000022    0
* PlayOnLinux 4.1.9-dev
    - Tested with Wine 1.3.37, 1.4.1
    - Same crash on exit
    - Can be silenced by POL_Call POL_Install_DisableCrashDialog + POL_Shortcut_QuietDebug (ugly)
    - Seems to be a known issue: http://portingteam.com/files/file/6422-conflict-desert-storm/ Oh, well

GOG installer v2

* PlayOnLinux 4.2.2-dev
    - Tested with Wine 1.4.1
    - Install path GOG Games/Conflict - Desert Storm/
    - Shortcuts:
        * Conflict - Desert Storm	["DesertStorm.exe" ]
        * Manual	["manual.pdf" ]
