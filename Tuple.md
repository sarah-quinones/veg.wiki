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
  Tuple<int, float> t{tuplify, 3, 2.5};
  dbg(t); // prints { 3, +2.5000e+00, }

  t[0_c] = 13;
  t[1_c] = 3.5F;
  dbg(t); // prints { 13, +3.5000e+00, }
}
```

# Interface
## Constructors
### Tuple constructor
```cpp
Tuple<Ts...>::Tuple(Tuplify /*tuplify*/, Ts... args) noexcept(nothrow_movable<Ts> && ...);

template <typename... Fns>
Tuple<Ts...>::Tuple(InPlace<Tuplify> /*inplace[tuplify]*/, Fns... fns) noexcept(nothrow_fn_once<Fns, Ts> && ...)
requires(fn_once<Fns, Ts> && ...);
```
Builds a tuple from the provided arguments, or in place by calling the provided functions.
***
```cpp
auto Tuple<Ts...>::as_ref() const& noexcept -> Tuple<Ref<Ts>...>
auto Tuple<Ts...>::as_mut() & noexcept -> Tuple<Ref<Ts>...>
```
Returns a tuple of [mutable] [references](Ref-RefMut) to the contained values.
***
```cpp
template <isize I>
auto Tuple<Ts...>::operator[](Fix<I>) const& noexcept -> Ts[I] const&
requires (I < sizeof...(Ts));

template <isize I>
auto Tuple<Ts...>::operator[](Fix<I>) & noexcept -> Ts[I]&
requires (I < sizeof...(Ts));

template <isize I>
auto Tuple<Ts...>::operator[](Fix<I>) && noexcept(nothrow_movable<Ts[I]>) -> Ts[I]
requires (I < sizeof...(Ts));
```
Returns the I-th value or a [mutable] reference to it.