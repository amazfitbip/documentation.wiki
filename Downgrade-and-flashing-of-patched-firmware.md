The firmware downgrade and flashing patched firmware require to use unofficial tools.

Since release 0.20.2  gadgetbridge have added support for amazfit bip.
You can get it on [[https://f-droid.org/repository/browse/?fdid=nodomain.freeyourgadget.gadgetbridge|F-droid]]

This is very experimental and dangerous process, expecially with patched firmware.

If you really want to risk your device, you can do the following to try
a downgrade (this is totally alpha quality). And don't be confused that
Gadgetbridge will tell you you have a Mi Band.

1) remove mifit
2) Download and install Gadgetbridge
3) pair your Amazfit Bip and connect
4) Open your favourite file manager and open.gps, then .res, then .fw file. You will be prompted to open with gadgetbridge. IMPORTANT ORDER (took about 20
Minutes for gps and fw and 10 minutes for res)
5) the watch will reboot itself, Gadgetbridge will still think it is
updating, so force close it once
6) you can uninstall gadgetbridge and reinstall a mi fit aligned with the installed firmware level.  deactivate autoupdate or you will get unespected firmware upgrade.

I did this just now with an upgrade from 0.0.7.90 to 0.0.8.74, without
problems, but still I don't want you to brick your watch. So AT YOUR
OWN RISK 

Successfull and tested operations:
0.0.7.90 --> 0.0.8.74 
0.0.8.20 --> 0.0.8.10  
0.0.8.10 --> 0.0.8.10 en  
0.0.8.10en --> 0.0.8.74it
