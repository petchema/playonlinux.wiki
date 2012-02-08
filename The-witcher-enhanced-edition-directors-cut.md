* A non GoG-specific POL script exists: http://www.playonlinux.com/repository/?script=340
    - DDV, Enhanced Edition => crash (could not find gdiplus.dll that the script is supposed to install)

* COG10:
    - Install ok, needs DX9 (modern), Microsoft Visual C++ 2005 redist, optim registry:

  REGEDIT4
  
  [HKEY_CURRENT_USER\Software\Wine\Direct3D]
  "DirectDrawRender"="opengl"
  "OffscreenRenderingMode"="fbo"
  "PixelShaderMode"="enabled"
  "RenderTargetLockMode"="textex"
  "UseGLSL"="enabled"
  "VideoMemorySize"="512"
