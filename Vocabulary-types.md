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

# [Uwunion](uwunion)
`#include <veg/uwunion.hpp>`  
Lightweight(ish) sum type.  

# [Vec](vec)
`#include <veg/vec.hpp>`  
Contiguous container type, supports the use of custom allocators through `veg`'s allocator interface.
