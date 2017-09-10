Inside the MiFit.apk you can find the assets folder that contains a lot of stuff including firmware files for each mi gadgets.

The firmware files for Amazfit Bit are:  
[[assets\Mili_chaohu.gps|Mili_chaohu.gps]]  
[[assets\Mili_chaohu.fw|Mili_chaohu.fw]]  
[[assets\Mili_chaohu.res|Mili_chaohu.res]]  

Original fw 0.0.7.90

| Apk version | fw       | fw-md5                           | res | res-md5                          | gps  | gps-md5 |
| ----------- | -------- | -------------------------------- | --- | -------------------------------- | ---- | ------- |
| MiFit 2.4.2 | 0.0.1.6  | 1e1b94c3c815540ad46c437e8b543d5c | n/a | n/a                              | n/a  | n/a     |
| [[MiFit 3.0.0]] | 0.0.8.10 | d5e10b1b25f9a2a4cabba0ca8ff64b87 | 07  | 2283a4d78058321c6eed60ea17dc83b1 | n/a  | db27b914056153ff47f137fd0f91209e |
| [[MiFit 3.0.1]] | 0.0.8.10 | d5e10b1b25f9a2a4cabba0ca8ff64b87 | 07  | 2283a4d78058321c6eed60ea17dc83b1 | n/a  | db27b914056153ff47f137fd0f91209e |
| [[MiFit 3.0.2]] | 0.0.8.20 | d737c210d960ac552dba9e3d88d96a3e | 07  | 2283a4d78058321c6eed60ea17dc83b1 | n/a  | db27b914056153ff47f137fd0f91209e |
| [[MiFit 3.0.3]] | 0.0.8.20 | d737c210d960ac552dba9e3d88d96a3e | 07  | 2283a4d78058321c6eed60ea17dc83b1 | n/a  | db27b914056153ff47f137fd0f91209e |
| [[MiFit 3.0.4]] | 0.0.8.32 | 2e20c581bad02f849b1c7ddf9d2beb94 | 0A  | ddc3c7075de22e8a82229a5d4e660532 | n/a  | db27b914056153ff47f137fd0f91209e |
| [[MiFit 3.0.5]] | 0.0.8.74 | bc0eccb54246a999ceb0052ed0f542d8 | 0C  | 88a6675421ae9a58b2d7b85a8782842d | n/a  | db27b914056153ff47f137fd0f91209e |
| [[MiFit 3.0.6]] | 0.0.8.88 | | | | n/a  | |


By looking for CFG-59 you should get the touchscreen configuration data. (unconfirmed)

By looking for IT7259FW you get the touchscreen chip firmware. It is upgraded if necessary by the firmware itself:
the 4 byte after this string are the touch screen firmware version  
0.0.1.6: 1.13.0.5   
0.0.8.10+: 1.13.1.6  

