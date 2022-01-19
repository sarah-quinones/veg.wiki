`veg` is a c++ utility library with some commonly used vocabulary types, functional utilities, assertion macros and basic struct reflection.

### Goals
 - correctness
 - compile time and runtime performance
 - noexcept correctness
 - being sfinae friendly and providing friendly diagnostics
 - constexpr support (since c++14)

### Non-goals
 - abi stability
 - api stability (until 1.0)
 - compatibility with standard library beyond what is provided for other types. i'm not opposed to the idea, it's just a bunch of work
 - constexpr heap allocations
 - full c++11 constexpr support

# [Vocabulary types](vocabulary)
Various types for general-purpose programming.

## [assert](assert)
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

## [box](box)
todo!()

## [compare](compare)
`#include <veg/util/compare.hpp>`  
todo!()

## [dbg](dbg)
`#include <veg/util/dbg.hpp>`  
Pretty debug printing of various classes. Supports primitives as well as `veg`'s vocabulary types. It also allows for customization in order to support user defined types, and provides a reflection-based default implementation.

## [fn dyn](fn_dyn)
`#include <veg/fn_dyn.hpp>`  
todo!()

## [functional](functional)
todo!()

## [indexing](indexing)  
`#include <veg/util/index.hpp>`  
`isize` constant indexing types (`Fix<N>`) and a dynamic one (`Dyn`). As well as user defined literals for creating them (e.g., `1_v => Dyn{1}`, `2_c => Fix<2>{}`).
The compile-time constants are used for index accessing in `Tuple` and `Uwunion`.

## [memory](memory)
todo!()

## [type traits](type_traits)
`#include <veg/type_traits/...>`  
Concept-like type traits.

