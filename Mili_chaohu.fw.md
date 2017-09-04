The SOC should be a DA14580-01 that is an ARM Cortex M0.

Is possible to decompile portions of the firmware file with IDAPro.

Downgrade is possible, but not with mi fit.

Firmware upgrade seems controlled by the firmware itself and are initiated using bluetooth.

@0x9280 - probably secondary boot loader (maybe used for flash programming)


0.8.0.74 (note: these patch is still untested)  
To look for function easly you can look for these pattern
eg: /40 F2 2D 10/ -- 2d 10 = (2d 10 = id image 301)

* @0x00042B54 - setup menu function  
   00042B86  40 21 --> 00 21  
* @0x000495E0 - home menu function  
   00049612  40 21 --> 00 21  
* @0x00027B9C - alarm menu function  
   00027BCE 41 21 —> 00 21  
* @0x0002877C - compass menu function  
   000287AE  33 21 —> 00 21  
* @0x0004EEB4 - weather menu function  
   0004EEE6  40 21 --> 00 21  
* @0x0004B8A8 - chrono menu function  
   0004B8DA  34 21 --> 00 21  
* @0x0004BA28 - chrono submenu function  
   0004BA7A  39 21 --> 00 21  
   0004BAC2  42 21 --> 00 21  
* @0x00046AA8 - activity menu function  
   00046ADA  40 21 --> 00 21  
* @0x00046638 - outdoor submenu function  
   00046652  38 21 --> 00 21  
* @0x0004609C - indoor submenu function  
   000460B6  39 21 --> 00 21  
* 0x00044A50 - ride submenu function  
   00044A6A  42 21 --> 00 21  
* @0x00048D58 - walk submenu function  
   00048D72  40 21 --> 00 21  
* @0x00045A34 - history submenu function  
   00045A4E  43 21 --> 00 21  
* @0x00047BB8 - activity setup submenu function  
   00047BD0  2C 21 --> 00 21  
