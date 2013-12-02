* PlayOnLinux 4.1.2-dev
    - Tested with Wine 1.5.5
    - Install path Program Files/GOG.com/Unreal Gold/
    - Shortcuts:
        * Manual	["Manual/Manual.pdf" ]
        * Readme	["Help/ReadMe.txt" ]
        * Unreal Gold	["gogwrap.exe" GOGUNREAL]
    - wrapper seems to run Unreal.exe with affinity on one CPU
    - http://appdb.winehq.org/objectManager.php?sClass=version&iId=16595&iTestingId=63897 : unzip http://oldunreal.com/patch/OMP-UGOLD-V0.2.zip
        * cp OpenGLDrv.dll $INSTALLPATH/System/OpenGlDrv.dll
        * cp OpenGlDrv.int $INSTALLPATH/System/OpenGlDrv.int
        * cp Unreal.exe $INSTALLPATH/System/Unreal.exe 
        * cp UCC.exe $INSTALLPATH/System/UCC.exe 
        * cp Setup.exe $INSTALLPATH/System/
        * $INSTALLPATH/System/Unreal.ini: s/^GameRenderDevice=.*/GameRenderDevice=OpenGLDrv.OpenGLRenderDevice/
    - http://www.oldunreal.com/specialpatches.html

GOG installer v2

* PlayOnLinux 4.2.2-dev
    - Tested with Wine 1.4.1
    - Complains about sdbinst.exe
    - Install path GOG Games/Unreal Gold/
    - Shortcuts:
        * Unreal Gold	["System/Unreal.exe" ]
        * Readme	["Help/ReadMe.txt" ]
        * Manual	["Manual/Manual.pdf" ]
        * UnrealEd	["System/UnrealEd.exe" ]
