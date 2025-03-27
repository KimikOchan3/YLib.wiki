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

### `num:lsetsize(V:vec2)`
Sets the size of LCD (num) to V
