* Script for non-GOG exists, but makes for an instantly crashing game
    - wine: Call from 0x7b83b9f2 to unimplemented function msvcp80.dll.??0?$basic_ostringstream@DU?$char_traits@D@std@@V?$allocator@D@2@@std@@QAE@H@Z, aborting
* PlayOnLinux 4.1.8-dev
    - Tested with Wine 1.5.11
    - Install path Program Files/GOG.com/Far Cry 2/
    - Shortcuts:
        * Manual	["manual.pdf" ]
        * Safe Mode	["bin/farcry2.exe" -RenderProfile_ResolutionX 640 -RenderProfile_ResolutionY 480 -RenderProfile_RefreshRate 0]
        * Editor	["bin/FC2Editor.exe" ]
        * Benchmark	["bin/FC2BenchmarkTool.exe" ]
        * Dedicated Server	["bin/FC2ServerLauncher.exe" ]
        * Far Cry 2 with Fortunes Pack	["bin/farcry2.exe" ]
    - wine: Call from 0x7b83bf12 to unimplemented function d3dx9_36.dll.D3DXGetShaderInputSemantics, aborting
        * Install d3dx9_36
* PlayOnLinux 4.1.10-dev
    - Tested with Wine 1.5.11
    - Install path GOG Games/Far Cry 2 Fortune's Edition/
    - Shortcuts:
        * Far Cry 2 Fortune's Edition	["bin/farcry2.exe" ]
        * Readme	["ReadMe.txt" ]
        * Manual	["manual.pdf" ]
        * Safe Mode	["bin/farcry2.exe" -RenderProfile_ResolutionX 640 -RenderProfile_ResolutionY 480 -RenderProfile_RefreshRate 0]
        * Editor	["bin/FC2Editor.exe" ]
        * Benchmark	["bin/FC2BenchmarkTool.exe" ]
        * Dedicated Server	["bin/FC2ServerLauncher.exe" ]
    - Tested with 1.4.1
        * Same crash as non-GOG script