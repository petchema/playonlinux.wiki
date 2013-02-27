* PlayOnLinux 4.1.10-dev
    - Tested with Wine 1.5.24
    - Install path Program Files/GOG.com/Zork Grand Inquisitor/
    - Shortcuts:
        * Manual	["manual.pdf" ]
        * Readme	["README.rtf" ]
        * Customer Support	["Customer_support.htm" ]
        * Zork Grand Inquisitor	["zpeed.exe" ]

zpeed.ahk:

    ; <COMPILER: v1.0.47.6>
    ClipCursor( Confine=False, x1=0 , y1=0, x2=1, y2=1 ) {
     VarSetCapacity(R,16,0),  NumPut(x1,&R+0),NumPut(y1,&R+4),NumPut(x2,&R+8),NumPut(y2,&R+12)
    Return Confine ? DllCall( "ClipCursor" ) : DllCall( "ClipCursor", UInt,&R )
    }
    
    RegRead, InstallDir, HKEY_LOCAL_MACHINE, SOFTWARE\GOG.com\GOGZORKDARKINQUISITOR, PATH
    RegRead, LaunchParam, HKEY_LOCAL_MACHINE, SOFTWARE\GOG.com\GOGZORKDARKINQUISITOR, LAUNCHPARAM
    
    IniWrite, 0, %InstallDir%Inquis.ini, ZorkGrandInquisitor, PanaRotateSpeed
    
    Run, %InstallDir%zgiwin.exe %LaunchParam%, %InstallDir%
    sleep 8000
    ClipCursor( Confine, 65, 0, A_screenwidth-63, A_screenheight)
    
    WinWait, Zork
    WinWaitClose
    ExitApp
    
    *ScrollLock::
    Confine := !Confine
    
    ClipCursor( Confine, 65, 0, A_screenwidth-63, A_screenheight)
    Return
