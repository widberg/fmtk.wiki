string "PATCH_FLAGS_p_D_b_l"  

lowercase = disabled  
uppercase = enabled  

all or'd together  

p = 0x6C181 - PAL on, NTSC off  
    implies 0x80 - 50 on, 60 off  
d = 0x2000 - unused?  
b = 0x1000 - unused?, on by default regardless of letter case  
l = 0x800 - related to big files, definitions, unused?  

no letter  
0x8000 - warns on below 30 fps on and 60 off in display fps, "2 Frames" option in popup menu, on by default  
0x80000 - save game location related, creates a folder if unset, off by default  

default = 0x6C000 | 0x1800 = 0x6D800