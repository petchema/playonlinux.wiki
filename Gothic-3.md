"Gothic 3 pb/cpt/sb rvc1.6 iv1.60.29"
* PlayOnLinux 4.1.3-dev
    - Tested with Wine 1.5.5
    - Install path Program Files/GOG.com/Gothic 3/
    - Shortcuts:
        * Readme	["readme.txt" ]
        * Manual	["Manual.pdf" ]
        * Gothic 3	["Gothic3.exe" ]
    - err:d3dcompiler:compile_shader HLSL shader parsing failed.
        * Fixed by dxfullsetup
    - Slow loading
    - Black sky, black stains on the ground, very slow
    - Installed the community patch 1.74
        * Immediately fixes some issues like keyboard remapping
        * exitcode != 0 though
    - Still very slow, most probably default settings are way too high
    - Mouse escapes, enable mousewrapoverride=force
        * Much worse. GrabFullScreen?
            * No... DXGrab?
                * Nope :( Mark as broken
    - Still black sky, black stains on the ground
        * Use Direct3D/AlwaysOffscreen=enabled as a workaround http://bugs.winehq.org/show_bug.cgi?id=23012
    - According to Alexey Loukianov http://appdb.winehq.org/objectManager.php?sClass=version&iId=6012&iTestingId=71819, need Timer.ThreadSafe=false in Ini/ge3.ini for good performance
        * in GOG edition, there's no Timer.ThreadSafe key in this file...?
    - Tweaks: http://forum.nordicgames.at/showthread.php?126976-INI-Tweaks-How-to-make-G3-look-and-perform-better!
* PlayOnLinux 4.2.2-dev
    - Tested with Wine 1.5.15
    - Install path Program Files/GOG.com/Gothic 3/
    - Shortcuts:
        * Readme	["readme.txt" ]
        * Manual	["Manual.pdf" ]
        * Gothic 3	["Gothic3.exe" ]
    - "eCShaderMaterialAdmin: Compile shader material cache, this may take several minutes!!! Press button to start." Ok => doesn't seem to complete ever.
        * Game works again after installing Community Patch 1.75.14 on top of it. Not sure of the consequences.
        * Workaround: use \users\$LOGIN\My Documents\Gothic3\Shader.Cache from Community patch

GOG installer v2

* PlayOnLinux 4.2.2-dev
    - Tested with Wine 1.5.15
    - the installer detects corruption and aborts http://www.gog.com/forum/gothic_series/gothic_3_downloader_v20016_error
