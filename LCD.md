# Wire LCD Library for E2
A library for simplifying work with wire LCD displays via E2.

# Main Functions:
### `xwl:lstart(N)`
Required function. It should be called before starting to work with the LCD through the library. Assigns an identification number (N) to the LCD screen (xwl).
Example:
```
@inputs LCD:wirelink
#include "yulcd_lib"
if(first()){
    LCD:lstart(1)
}
```
It is recommended to put the function in if(first()). 
Note that specifying an already used ID for another screen will overwrite it.

### `vec2 = num:lgetsize()`
Returns size of LCD (num)

### `num:lsetsize(V:vec2)`
Sets the size of LCD (num) to V

```
@inputs LCD:wirelink
#include "yulcd_lib"
if(first()){
    LCD:lstart(1)
    1:lsetsize(vec2(56, 16))
}
```
### `num:info()`
Displays info screen. (autocall on start, use `lclear` after `lstart`)

# Clear functions

### `num:lclear()`
Clears full screen

### `num:lclrow()`
Clears one line where the cursor is located

# Modifying display color

### `num:lbgcolor(V:vec)`
Sets the color of the background (text) of the display to V

### `num:lfgcolor(V:vec)`
Sets the color of the foreground (text) of the display to V

### `num:lcolors(F:vec, B:vec)`
Sets the foreground (text) color to F and the background text to B.

# Cursor settings

### `num:lshiftCur(CuS, ScS)`
Changes cursor's auto-shift settings. 
CuS - Cursor shifting (0 - forward, 1 - backward).
ScS - Screen shifting (0 - off, 1 - on)

### `V2 = num:lgetcur()`
Returns zero-based cursor position as vector2 ([0, 0] - will be the top-left corner).

### `num:lsetcur(X, Y)`
Sets cursor position to X Y (zero-based, [0, 0] - top-left corner)

#Text editing

### `num:lwrite(S:str, ...A, Sh)`
Writes and wraps text 'S'. 
Optional params: A, Sh.
A = (Alignment: 0 - no alignment(print from cursor), 1 - left alignment, 2 - center alignment, 3 - right alignment).
Sh = shifts cursor to Sh lines down after writing string. X of cursor sets to 0 (to left border).

### `num:lwritebound(S:str, ...A, Sh)`
The same as `lwrite()`, except that it cuts the line to the width of the screen, instead of wrapping.

### `num:lwritecode(number)`
Writes character using unicode id.

