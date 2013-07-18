* PlayOnLinux 4.1.9-dev
    - Tested with With 1.5.16
    - Install path Program Files/GOG.com/Legacy of Kain Defiance/
    - Shortcuts:
        * Manual	["manual.pdf" ]
        * Legacy of Kain Defiance	["defiance.exe" ]

GOG installer v2

* PlayOnLinux 4.2.2-dev
    - Tested with Wine 1.4.1
    - Install path GOG Games/Legacy of Kain Defiance/
    - Shortcuts:
        * Legacy of Kain Defiance	["defiance.exe" ]
        * Manual	["manual.pdf" ]
        * Settings	["defiance.exe" -setup]
    - (lot of fuss below because of badly installed video driver. Wine 1.4.1 works)

    wine: Unhandled page fault on read access to 0x00000050 at address 0x523b37 (thread 0025), starting debugger...
    Unhandled exception: page fault on read access to 0x00000050 in 32-bit code (0x00523b37).
    Register dump:
     CS:0023 SS:002b DS:002b ES:002b FS:0063 GS:006b
     EIP:00523b37 ESP:063ae9fc EBP:063aea18 EFLAGS:00210202(  R- --  I   - - - )
     EAX:005568e8 EBX:7bca4eec ECX:00000000 EDX:ffffffff
     ESI:7ffccf10 EDI:00523b20
    Stack dump:
    0x063ae9fc:  7ffccf10 063aea18 7bca4eec 00000000
    0x063aea0c:  f741fee2 00000000 00000000 063aea28
    0x063aea1c:  7bc714e0 00000000 7bca4eec 063aeaf8
    0x063aea2c:  7bc7173d 00523b20 00000000 00000000
    0x063aea3c:  00000000 ffffffff 7bc882d0 7b83af30
    0x063aea4c:  7bca4eec 7ffccf10 00523b20 063aeaf8
    Backtrace:
    =>0 0x00523b37 in defiance (+0x123b37) (0x063aea18)
      1 0x7bc714e0 call_thread_func_wrapper+0xb() in ntdll (0x063aea28)
      2 0x7bc7173d call_thread_func+0x7c() in ntdll (0x063aeaf8)
      3 0x7bc714be RtlRaiseException+0x21() in ntdll (0x063aeb18)
      4 0x7bc7b209 in ntdll (+0x6b208) (0x063af368)
      5 0xf756ca0d start_thread+0xbc() in libpthread.so.0 (0x063af468)
      6 0xf74cbefe __clone+0x5d() in libc.so.6 (0x00000000)
      7 0xf74cbefe __clone+0x5d() in libc.so.6 (0x00000000)
    ...

    - Tested with Wine 1.5.0: same crash
    - Tested with Wine 1.5.1, 1.5.2, 1.5.4, 1.5.7, 1.5.15, 1.5.22, 1.5.24: works sometimes
    - Tested with Wine 1.5.25: crash
    - Tested with Wine 1.5.29, 1.5.31, 1.6-rc1, 1.6-rc5: works sometimes
    - same instabilities by installing old version with old script, so it must come from new drivers, or new libs...

