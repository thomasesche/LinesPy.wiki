Display the text `text` in the standard output with options for size, color, anchor point, and blinking:   

`print(text, size=12, color="black", anchor="no", blink=0)`

Display the text text at coordinates `x` `y` with options for size, color, anchor point, and blinking:

`print(text, x, y, size=12, color="black", anchor="no", blink=0)`  

The different options are:  
	
   - `size`: text size (default is `12 pt`);  
   - `color`: text color (default is black);  
  - `anchor`: defines the anchor point (default is northwest “no”) with values: `no`, `nc`, `ne`, `co`, `cc`, `ce`, `so`, `sc`, and `se`;  
  - `blink`: text blinking duration in seconds (no blinking by default).  