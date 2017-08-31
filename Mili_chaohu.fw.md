The SOC should be a DA14580-01 that is an ARM Cortex M0.

Is possible to decompile portions of the firmware file with IDAPro.

Downgrade is possible, but not with mi fit.

Firmware upgrade seems controlled by the firmware itself and are initiated using bluetooth.

0.8.0.74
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

* @0x00048D58 - walk submenu function  
   00048D72  40 21 --> 00 21  