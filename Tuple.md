# [Source](https://github.com/kitegi/veg/blob/main/include/veg/tuple.hpp)
```cpp
#include <veg/tuple.hpp>
```
```cpp
namespace veg {
template <typename... Ts>
struct Tuple { /*...*/ };
} // namespace veg
```
A lightweight tuple type with `operator[]` access notation and support for structured bindings (since C++17).

Example:  
```cpp
#include <veg/tuple.hpp>

using namespace veg;
auto main() -> int {
  Tuple<int, float> t;
  t[0_c] = 13;
  t[1_c] = 3.5F;
  dbg(t); // prints { 13, +3.5000e+00, }
}
```