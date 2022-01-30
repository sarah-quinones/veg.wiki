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
Returns a tuple of [mutable] [references](ref[mut]) to the contained values.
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

# Traits
Implements the [`fmt::Debug<Tuple<Ts...>>`](Debug) trait: prints the contained values.
Implements the [`cmp::Ord<Tuple<Ts...>, Tuple<Us...>>`](Compare) trait and `operator==`: compares the contained values lexicographically.

# Helper free functions
## Tuplify
```cpp
template <typename... Ts>
auto tuplify(Ts... args) noexcept(nothrow_movable<Ts> && ...) -> Tuple<Ts...>;
```
Returns a tuple of the given arguments.

Example:
```cpp
Tuple<int, float> t0{tuplify, 1, 2.5F};
auto t1 = tuplify(1, 2.5F);
VEG_ASSERT(t0 == t1);
```

***
## With
```cpp
namespace tuple {
template <typename... Fns, typename... Ts = meta::invoke_result_t<Fns>...>
auto with(Fns... fns) noexcept(nothrow_fn_once<Fns, Ts> && ...) -> Tuple<Ts...>
requires (fn_once<Fns, Ts> && ...);
} // namespace tuple
```
Returns a tuple created by calling the given functions.

Example:
```cpp
Tuple<int, float> t0{tuplify, 1, 2.5F};
auto t1 = tuple::with(
  [](){ return 1; },
  [](){ return 2.5F; }
);
VEG_ASSERT(t0 == t1);
```

***
## Zip
```cpp
namespace tuple {
template <typename... Tuples>
auto zip(Tuples... tuples) noexcept(nothrow_movable<Tuples> && ...) -> Zip<Tuples>
requires (tuple<Tuples> && ...);
} // namespace tuple
```
`tuple<Tuples>` checks if the type is a tuple (inherits publicly and unambiguously from one `Tuple<Ts...>`).

Returns a tuple of tuples, whose Ith element is a tuple containing the Ith element from each parameter tuple.

Example:
```cpp
auto t0 = tuplify(1, 2, 3);
auto t1 = tuplify(4, 5, 6);

auto t_zipped = tuple::zip(VEG_FWD(t0), VEG_FWD(t1));
VEG_ASSERT(t_zipped == tuplify(
  tuplify(1, 4),
  tuplify(2, 5),
  tuplify(3, 6)
));
```

***
## Cat
```cpp
namespace tuple {
template <typename... Tuples>
auto cat(Tuples... tuples) noexcept(nothrow_movable<Tuples> && ...) -> Cat<Tuples>
requires (tuple<Tuples> && ...);
} // namespace tuple
```
`tuple<Tuples>` checks if the type is a tuple (inherits publicly and unambiguously from one `Tuple<Ts...>`).

Returns a tuple that contains the elements of the first tuple, followed by the elements of the second tuple, and so on.

Example:
```cpp
auto t0 = tuplify(1, 2, 3);
auto t1 = tuplify(4, 5, 6);

auto t_catted = tuple::cat(VEG_FWD(t0), VEG_FWD(t1));
VEG_ASSERT(t_catted == tuplify(1, 2, 3, 4, 5, 6));
```

***
## Unpack
```cpp
namespace tuple {
template <typename Fn, typename... Ts, typename Ret = meta::invoke_result_t<Fn, Ts...>>
auto unpack(Tuple<Ts...> tuple, Fn fn) noexcept(nothrow_fn_once<Fn, Ret, Ts...>)
requires fn_once<Fn, Ret, Ts...>;
} // namespace tuple
```
Returns `VEG_FWD(fn)(VEG_FWD(tuple.0), VEG_FWD(tuple.1), ...)`.

Example:
```cpp
auto t = tuplify(2, 5):
VEG_ASSERT(tuple::unpack(
  VEG_FWD(t),
  [](auto a, auto b) { return a + b; }
) == 7);
```

***
## For each

***
## Map
