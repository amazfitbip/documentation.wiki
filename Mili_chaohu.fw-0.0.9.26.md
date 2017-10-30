(note: these patch is still untested)  
To look for function easly you can look for these pattern
eg: /40 F2 2D 10/ -- 2d 10 = (2d 10 = id image 301)

* /40 F2 29 10/ - setup menu function  
   40 21 --> 00 21  
* /40 F2 2D 10/ - home menu function  
   40 21 --> 00 21  
* /40 F2 25 10/ - alarm menu function  
   41 21 —> 00 21  
* /40 F2 27 10/ - compass menu function  
   33 21 —> 00 21  
* /40 F2 31 10/ - weather menu function  
   40 21 --> 00 21  
* /40 F2 2F 10/ - chrono menu function  
   34 21 --> 00 21  
* /40 F2 33 10/ - chrono submenu function  
   39 21 --> 00 21  
   42 21 --> 00 21  
* /40 F2 2B 10/ - activity menu function  
   40 21 --> 00 21  
* /4F F4 A1 70/ - outdoor submenu function  
   38 21 --> 00 21  
* /4F F4 A0 70/ - indoor submenu function  
   39 21 --> 00 21  
* /4F F4 9E 70/ - ride submenu function  
   42 21 --> 00 21  
* /4F F4 A2 70/ - walk submenu function  
   40 21 --> 00 21  
* /4F F4 9F 70/ - history submenu function  
   43 21 --> 00 21  
* /3B 21 5D 20/ - activity setup submenu function  
   2C 21 --> 00 21  
