The SOC should be a DA14580-01 that is an ARM Cortex M0.

Is possible to decompile portions of the firmware file with IDAPro.

Downgrade is possible, but not with mi fit.

Firmware upgrade seems controlled by the firmware itself and are initiated using bluetooth.

@0x9280 - probably secondary boot loader (maybe used for flash programming)

to decompile correctly the main application the load offset should be 0x8008000

[[Mili_chaohu.fw 0.0.8.74]] 
[[Mili_chaohu.fw 0.0.8.88]] 
