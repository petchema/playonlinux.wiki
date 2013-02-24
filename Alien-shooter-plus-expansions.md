* PlayOnLinux 4.1.10-dev
    - Tested with Wine 1.5.23
    - Install path Program Files/GOG.com/Alien Shooter and Expansions/
    - Shortcuts:
        * Readme	["readme.txt" ]
        * Manual	["manual.pdf" ]
        * Alien Shooter and Expansions	["AlienShooter.exe" ]
    - Silent crash on death (or even randomly, explosions,... ?) http://bugs.winehq.org/show_bug.cgi?id=30927

warn+all trace:

    warn:d3d8:IDirect3DSurface8Impl_LockRect Trying to lock an invalid rectangle, returning D3DERR_INVALIDCALL
    warn:d3d:wined3d_dll_destroy Leftover wndproc table entry 0x134908.
    warn:driver:CloseDriver Failed to close driver
    warn:driver:CloseDriver Failed to close driver
    warn:driver:CloseDriver Failed to close driver
    warn:driver:CloseDriver Failed to close driver
    warn:driver:CloseDriver Failed to close driver
    warn:driver:CloseDriver Failed to close driver
    warn:driver:CloseDriver Failed to close driver
    warn:driver:CloseDriver Failed to close driver
    err:mmtime:TIME_MMTimeStop Timer still active?!
    err:d3d:wined3d_wndproc Window 0x30058 is not registered with wined3d.
    warn:gdi:GDI_GetObjPtr Invalid handle (nil)
    warn:gdi:GDI_GetObjPtr Invalid handle (nil)
    warn:gdi:GDI_GetObjPtr Invalid handle (nil)
    warn:rpc:RPCRT4_default_receive_fragment Short read of header, -1 bytes
    warn:rpc:RPCRT4_io_thread receive failed with error 6be
    warn:rpc:RPCRT4_SendWithAuth rpcrt4_conn_write failed (auth)
