# [assert](assert)
`#include <veg/util/assert.hpp>`  
Pretty assertion macros that do basic expression decomposition. Example:
```cpp
#include <veg/util/assert.hpp>

int main() {
  int x = 2;
  int y = 3;
  VEG_ASSERT(x == y);
}
```
Displays this error message. Note: function parsing is currently only supported on recent versions of clang and gcc, and doesn't handle all the cases correctly.
![Image of error message in terminal (text version provided below)](https://user-images.githubusercontent.com/40109184/150032652-eeb0cf3f-279f-480b-aa9f-89ba6dbdc4c6.png)

```
1 assertion failed
in function:
int main()
a.cpp:6:
fn main()

returns: int
fatal assertion `x == y' failed:
assertion expands to: `2 == 3'
terminate called without an active exception
[1]    27979 IOT instruction (core dumped)  ./a.out
```
## [compare](compare)
`#include <veg/util/compare.hpp>`  
todo!()

## [dbg](dbg)
`#include <veg/util/dbg.hpp>`  
Pretty debug printing of various classes. Supports primitives as well as `veg`'s vocabulary types. It also allows for customization in order to support user defined types, and provides a reflection-based default implementation.
