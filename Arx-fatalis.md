* PlayOnLinux 4.1.2-dev
    - Tested with Wine 1.5.5
    - Install path Program Files/GOG.com/Arx Fatalis/
    - Shortcuts:
        * Readme	["readme.txt" ]
        * Manual	["manual.pdf" ]
        * Map	["map.pdf" ]
        * Arx Fatalis	["ARX.exe" ]
* Portrait not showing up on character creation screen
    - Problem since 1.5.1 http://bugs.winehq.org/show_bug.cgi?id=30328
* See also http://arx.parpg.net/
    - wget install-verify and install-copy scripts in some temp directory
    - sh install-copy ~/'.PlayOnLinux/wineprefix/ArxFatalis_gog/drive_c/Program Files/GOG.com/Arx Fatalis/' ~/.local/share/arx
   - Install arx binary the way you want (distro package, tarball...)
   - If you're confident it works, you can uninstall Arx Fatalis from PlayOnLinux.

GOG installer v2

* PlayOnLinux 4.2.2-dev
    - Tested with Wine 1.5.0
    - Install path GOG Games/Arx Fatalis/
    - Shortcuts:
        * Arx Fatalis	["ARX.exe" ]
        * Readme	["readme.txt" ]
        * Manual	["manual.pdf" ]
        * Map	["map.pdf" ]
    - Problem still exists with Wine 1.6.2 and 1.7.12, as it's a nVidia driver bug...