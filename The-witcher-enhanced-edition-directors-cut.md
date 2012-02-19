* AppDB: http://appdb.winehq.org/objectManager.php?bShowAll=true&bIsQueue=false&bIsRejected=false&sClass=version&sTitle=&sReturnTo=&iId=17527
    - Known remaining problem: gauges not appearing

* A non GoG-specific POL script exists: http://www.playonlinux.com/repository/?script=340
    - DDV, Enhanced Edition => crash (could not find gdiplus.dll that the script is supposed to install)

* COG10:
    - Install ok, needs DX9 (modern), Microsoft Visual C++ 2005 redist, creates shortcuts:
        * The Witcher Enhanced Edition Director's Cut [launcher.exe]
        * Manual                                      [manual.pdf]
        * Readme                                      [readme.rtf]


    - optim registry (all defaults those days):

      REGEDIT4
      
      [HKEY_CURRENT_USER\Software\Wine\Direct3D]
      "DirectDrawRender"="opengl"
      "OffscreenRenderingMode"="fbo"
      "PixelShaderMode"="enabled"
      "RenderTargetLockMode"="textex"
      "UseGLSL"="enabled"
      "VideoMemorySize"="512"

