* PlayOnLinux 4.0.19-dev
    - Tested with Wine 1.5.3
    - Works just right
    - One AppDB entry suggests __GL_ExtensionStringVersion=17700

* COG10:
    - Installs ok, creates shortcuts:
        * Anachronox                      [anox.exe]
        * Anachronox - fullscreen [1280]  [anox.exe +set gl_driver opengl32 +set vid_fullscreen 1 +set u_vid_fullscreen 1 +set gl_mode 8 +set u_gl_mode 8 %1 %2 %3 %4 %5 %6 %7 %8 %8]
        * Anachronox - fullscreen [640]   [anox.exe +set gl_driver opengl32 +set u_gl_mode 3 +set u_vid_fullscreen 1 +set gl_mode 3 +set vid_fullscreen 1 %1 %2 %3 %4 %5 %6 %7 %8 %8]
        * Anachronox - fullscreen [800]   [anox.exe +set gl_driver opengl32 +set u_gl_mode 4 +set u_vid_fullscreen 1 +set gl_mode 4 +set vid_fullscreen 1 %1 %2 %3 %4 %5 %6 %7 %8 %8]
        * GCT Setup                       [GCT Setup.exe]
        * Manual                          [manual.pdf]

GOG installer v2

* PlayOnLinux 4.2.2-dev
    - Tested with Wine 1.4.1
    - Install path GOG Games/Anachronox/
    - Shortcuts:
        * Anachronox	["anox.exe" ]
        * Manual	["manual.pdf" ]
        * GCT Setup	["GCT Setup.exe" ]
        * Anachronox - fullscreen [1280]	["anox.exe" +set gl_driver opengl32 +set vid_fullscreen 1 +set u_vid_fullscreen 1 +set gl_mode 8 +set u_gl_mode 8 %1 %2 %3 %4 %5 %6 %7 %8 %8]
        * Anachronox - fullscreen [800]	["anox.exe" +set gl_driver opengl32 +set u_gl_mode 4 +set u_vid_fullscreen 1 +set gl_mode 4 +set vid_fullscreen 1 %1 %2 %3 %4 %5 %6 %7 %8 %8]
        * Anachronox - fullscreen [640]	["anox.exe" +set gl_driver opengl32 +set u_gl_mode 3 +set u_vid_fullscreen 1 +set gl_mode 3 +set vid_fullscreen 1 %1 %2 %3 %4 %5 %6 %7 %8 %8]
