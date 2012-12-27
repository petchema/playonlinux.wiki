* PlayOnLinux 4.1.9-dev
    - Tested with Wine 1.4-dos_support_0.6
    - Install path GOG Games/Screamer 2/
    - Shortcuts:
        * Screamer 2	["DOSBOX/dosbox.exe" -conf "C:\GOG Games\Screamer 2\dosbox_screamer2.conf" -conf "C:\GOG Games\Screamer 2\dosbox_screamer2_single.conf" -noconsole -c exit]
        * Graphic Mode Setup	["DOSBOX/GOGDOSConfig.exe" GOGSCREAMER2]
        * Multiplayer	["DOSBOX/GOGDOSConfig.exe" GOGSCREAMER2 NET]
        * Settings	["DOSBOX/dosbox.exe" -conf "C:\GOG Games\Screamer 2\dosbox_screamer2.conf" -conf "C:\GOG Games\Screamer 2\dosbox_screamer2_settings.conf" -noconsole -c exit]
        * nGlide Settings	["nglide_config.exe" ]
        * Screamer 2 (3dfx)	["DOSBOX/dosbox.exe" -conf "C:\GOG Games\Screamer 2\dosbox_screamer2.conf" -conf "C:\GOG Games\Screamer 2\dosbox_screamer2_3dfx.conf" -noconsole -c exit]

dosbox_screamer2.conf:

    [dosbox]
    memsize=16
    [cpu]
    core=auto
    cycles=auto
    [mixer]
    rate=22050
    blocksize=2048
    prebuffer=1024
    [sblaster]
    sbtype=sb16
    sbbase=220
    irq=7
    dma=1
    hdma=5
    mixer=true
    oplmode=auto
    oplrate=22050
    [gus]
    gus=false

dosbox_screamer2_single.conf:

    [glide]
    glide=false
    [ipx]
    ipx=false
    [autoexec]
    @echo off
    cls
    mount C ..
    c:
    imgmount d .\GAME.DAT -t iso
    cls
    s2.bat
    cls
    exit
