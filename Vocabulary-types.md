# [Box](box)
`#include <veg/box.hpp>`  
A pointer type for heap allocation.

# [Fn Dyn](Fn-Dyn)
`#include <veg/fn_dyn.hpp>`  
Type-erased function view and owning types.

# [Option](option)
`#include <veg/option.hpp>`  
A type that may either hold a value or not.

# [Ref/RefMut](ref[mut])
`#include <veg/ref.hpp>`  
Lightweight wrapper around pointers (to const or mutable data) that ensures it can't be null. Has value semantics rather than reference semantics.

# [Slice/SliceMut](slice[mut])
`#include <veg/slice.hpp>`  
Lightweight wrapper around pointer (to const or mutable data) + size of a contiguous range.

# [Tuple](tuple)  
`#include <veg/tuple.hpp>`  
Lightweight product type. Supports structured bindings.  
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

# [Uwunion](uwunion)
`#include <veg/uwunion.hpp>`  
Lightweight(ish) sum type.  
Example:
```cpp
#include <veg/uwunion.hpp>

using namespace veg;
auto main() -> int {
  Uwunion<int, float> u(0_c, 3); // int is the active member
  u[0_c] = 13;
  dbg(u); // prints 13

  u.emplace(1_c, 3.5);
  dbg(u); // prints +3.5000e+00

  u[0_c]; // inactive member access is a runtime error
}
```

# [Vec](vec)
`#include <veg/vec.hpp>`  
Contiguous container type, supports the use of custom allocators through `veg`'s allocator interface.
