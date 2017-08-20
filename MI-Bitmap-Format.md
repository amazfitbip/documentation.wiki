The MI bitmap file format isn't a Windows Bitmap.

It seems a Raw indexed image (with a palette).

0x00000-0x0002: BMd  
0x00003-0x0007: probably menu level - artifact at same menu level have same value  
0x00008-0x0008: image width  
0x00009-0x000A: ????  
0x0000B-0x000C: number of word (4 bytes) composing the palette?  
0x0000D-0x000F: ????  
0x00010-??????: Palette?  
0x?????-<eof> : row image  

The image can be viewed using gimp (Raw image data functionality, by setting the offset and the image width) or 7yuv (by setting View->Header size and the image width)

