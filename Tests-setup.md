Main test setup:

* Laptop Asus X5DIN
    * CPU Intel T4400 2.2GHz
    * 4GB RAM
    * nVidia GeForce G102M, 512MB
    * Linux Debian Sid
    * current Debian-packaged nVidia driver

Alternate test setup:

* DELL Optiplex 760
    * CPU Intel E8600 3.33GHz 
    * 4GB RAM
    * ATI Radeon HD 3450 (RV620), 256MB
    * Linux Mint 14 Cinnamon
    * Default driver Gallium 3D
        - Neverwinter Nights: Ok (light tests)
        - League of Legends: display crash during _installation_ (no display updates, no control but mouse pointer movement, screen reset every 10s or so)
    * No longer supported by latest proprietary driver, need backported ATI 12.6 driver + X11 downgrade (http://www.ubuntuvibes.com/2012/10/how-to-install-amd-catalyst-legacy.html)
        - Neverwinter Nights: crash
        - League of Legends: crash when entering game
    * ?
        - for LoL the recommended system requirements seem to be 512MB VRAM, so it's not such a good test (minimum seems to be 64MB though http://lol.garena.com/support/general-support/80-graphics-troubleshooting )