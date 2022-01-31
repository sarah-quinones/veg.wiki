# [Source](https://github.com/kitegi/veg/blob/main/include/veg/uwunion.hpp)
```cpp
#include <veg/uwunion.hpp>
```

```cpp
namespace veg {
template <typename T, usize I>
using inner_ith = decltype(VEG_DECLVAL(T)[Fix<isize{I}>{}]);

template <typename... Ts>
struct Uwunion { /*...*/ };
} // namespace veg
```

A lightweight sum type. Works like a `union` but keeps track of the active member.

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

  unused(u[0_c]); // inactive member access is a runtime error
}
```

# Interface
## Destructor
```cpp
Uwunion<Ts...>::~Uwunion() noexcept(nothrow_destructible<Ts> && ...);
```
Destroys the active member.

***
## Constructors
### Uwunion Constructor
```cpp
template <typename I>
Uwunion<Ts...>::Uwunion(Fix<I> /* Fix<I>{} or I_c using UDL */, Ts[I] arg) noexcept(nothrow_movable<Ts[I]>);

template <typename T, isize I = position_of<T, Ts...>>
Uwunion<Ts...>::Uwunion(Tag<T> /* Tag<T>{} or tag<T> since C++14 */, Ts[I] arg) noexcept(nothrow_movable<Ts[I]>);

template <typename I, typename Fn>
Uwunion<Ts...>::Uwunion(InPlace<Fix<I>> /* inplace[Fix<I>{}] */ , Fn fn) noexcept(nothrow_fn_once<Fn, Ts[I]>)
requires fn_once<Fn, Ts[I]>;

template <typename T, typename I = position_of<T, Ts...>, typename Fn>
Uwunion<Ts...>::Uwunion(InPlace<Tag<T>> /* inplace[Tag<T>{}] */, Fn fn) noexcept(nothrow_fn_once<Fn, Ts[I]>)
requires fn_once<Fn, Ts[I]>;
```
Builds an Uwunion with the provided argument as the I-th member. Or by constructing it with the provided function.  

Example:
```cpp
#include <veg/uwunion.hpp>

using namespace veg;
auto main() -> int {
  using U = Uwunion<int, float>;
  U u0{0_c, 3};
  U u1{Tag<int>{}, 3};
  VEG_ASSERT(u0.index() == 0);
  VEG_ASSERT(u1.index() == 0);
  VEG_ASSERT(u0 == u1);

  U u2{1_c, 1.5F};
  U u3{Tag<float>{}, 1.5F};
  VEG_ASSERT(u2.index() == 1);
  VEG_ASSERT(u3.index() == 1);
  VEG_ASSERT(u2 == u3);
}
```
***
### Copy Constructor
```cpp
explicit Uwunion<Ts...>::Uwunion(Uwunion const&) noexcept(nothrow_copyable<Ts> && ...)
requires (copyable<Ts> && ...);
```
Copies the active member

### Move Constructor
```cpp
Uwunion<Ts...>::Uwunion(Uwunion&&) noexcept(nothrow_movable<Ts> && ...)
requires (movable<Ts> && ...);
```
Moves the active member
***
## Assignment
### Copy assignment
```cpp
auto Uwunion<Ts...>::operator=(Uwunion const&)& noexcept((nothrow_copyable<Ts> && nothrow_copy_assignable<Ts>) && ...) -> Uwunion&
requires ((copyable<Ts> && copy_assignable<Ts>) && ...)
```
If the active members of the source and destination are the same, performs copy assignment from the source to the destination. Otherwise, destroys the active member and copy-constructs the member from the source to the destination. The order of these operations is unspecified.

***
### Move assignment
```cpp
auto Uwunion<Ts...>::operator=(Uwunion &&)& noexcept((nothrow_movable<Ts> && nothrow_move_assignable<Ts>) && ...) -> Uwunion&
requires ((movable<Ts> && move_assignable<Ts>) && ...)
```
If the active members of the source and destination are the same, performs move assignment from the source to the destination. Otherwise, destroys the active member and move-constructs the member from the source to the destination. The order of these operations is unspecified.
***
## Uwunion Interface
### Active member check
```cpp
template <typename T>
auto Uwunion<Ts...>::holds(Tag<T> /* Tag<T>{} */) const noexcept -> bool;
```
Returns true if the active member is T. Otherwise, returns false.  
```cpp
auto Uwunion<Ts...>::index() const noexcept -> isize;
```
Returns the index of the active member.

Example:
```cpp
#include <veg/uwunion.hpp>

using namespace veg;
auto main() -> int {
  using U = Uwunion<int, float>; U u{0_c, 3};
  VEG_ASSERT(u.index() == 0);
  VEG_ASSERT(u.holds(Tag<int>{}));
}
```

### Access
```cpp
template <isize I>
auto Uwunion<Ts...>::operator[](Fix<I> /* Fix<I>{} */) const& noexcept -> Ts[I] const&
requires (I < sizeof...(Ts));

template <isize I>
auto Uwunion<Ts...>::operator[](Fix<I> /* Fix<I>{} */) & noexcept -> Ts[I]&
requires (I < sizeof...(Ts));

template <isize I>
auto Uwunion<Ts...>::operator[](Fix<I> /* Fix<I>{} */) && noexcept(nothrow_movable<Ts[I]>) -> Ts[I]
requires (I < sizeof...(Ts));

template <typename T, isize I = position_of<T, Ts...>>
auto Uwunion<Ts...>::operator[](Tag<T> /* Tag<T>{} */) const& noexcept -> Ts[I] const&;

template <typename T, isize I = position_of<T, Ts...>>
auto Uwunion<Ts...>::operator[](Tag<T> /* Tag<T>{} */) & noexcept -> Ts[I]&;

template <typename T, isize I = position_of<T, Ts...>>
auto Uwunion<Ts...>::operator[](Tag<T> /* Tag<T>{} */) && noexcept(nothrow_movable<Ts[I]>) -> Ts[I];

template <isize I>
auto Uwunion<Ts...>::unwrap(Fix<I> /* Fix<I>{} */) && noexcept(nothrow_movable<Ts[I]>) -> Ts[I]
requires (I < sizeof...(Ts));

template <isize I>
auto Uwunion<Ts...>::unwrap_unchecked(Fix<I> /* Fix<I>{} */) && noexcept(nothrow_movable<Ts[I]>) -> Ts[I]
requires (I < sizeof...(Ts));
```

Access the I-th union member or a [mutable] [reference](ref[mut]) to it. If the member is inactive, the program panics (except for unwrap_unchecked, where the behavior is undefined).

Example:
```cpp
#include <veg/uwunion.hpp>

auto main() -> int {
  using namespace veg;
  using U = Uwunion<int, float>;
  U u{0_c, 3};
  VEG_ASSERT(u[0_c] == 3);

  u[Tag<int>{}] = 4;
  VEG_ASSERT(u[0_c] == 4);
}
```

### Emplace
```cpp
template <isize I>
auto Uwunion<Ts...>::emplace(Fix<I> /* Fix<I>{} */, Ts[I] arg) noexcept(nothrow_movable<Ts[I]> && (nothrow_destructible<Ts> && ...)) -> RefMut<Ts[I]>
requires (I < sizeof...(Ts));

template <isize I, typename Fn>
auto Uwunion<Ts...>::emplace_with(Fix<I> /* Fix<I>{} */, Fn fn) noexcept(nothrow_fn_once<Fn, Ts[I]> && (nothrow_destructible<Ts> && ...)) -> RefMut<Ts[I]>
requires (fn_once<Fn, Ts[I]> && (I < sizeof...(Ts)));
```
Destroys the active member and replaces it with the provided argument, or by calling the provided function. The order of these operations is unspecified.  
Returns a mutable reference to the constructed value.

Example:
```cpp
#include <veg/uwunion.hpp>

auto main() -> int {
  using namespace veg;
  using U = Uwunion<int, float>;
  U u{0_c, 3};
  VEG_ASSERT(u[0_c] == 3);

  u.emplace(1_c, 1.5F);
  VEG_ASSERT(u[1_c] == 1.5F);
}
```
### Map
```cpp
template <typename Fn, typename... Rets = meta::invoke_result_t<Fn, Ts>...>
auto Uwunion<Ts...>::map(Fn fn) && noexcept(nothrow_fn_once<Fn, Rets, Ts> && ...) -> Uwunion<Rets...>
requires (fn_once<Fn, Rets, Ts> && ...);

template <typename Fn, typename... Rets = meta::invoke_result_t<inner_ith<Fn, Is>, Ts>...>
auto Uwunion<Ts...>::map_i(Fn fn) && noexcept(nothrow_fn_once<inner_ith<Fn, Is>, Rets, Ts> && ...) -> Uwunion<Rets...>
requires (fn_once<inner_ith<Fn, Is>, Rets, Ts> && ...);
```
Where `Is = [0, 1, ..., sizeof...(Ts) - 1]`.  
`map` takes a function object that can be called with any of the union members. Then calls it with the active member to produce another union of all the possible results.

`map_i` takes a tuple-ish (anything that has static `operator[]` indexing) of function objects that can be called with any of the union members. Then calls it with the active member to produce another union of all the possible results. This can be used when two `Ts` are equal but different outputs are desired for each one of them.

Example:
```cpp
#include <veg/uwunion.hpp>
#include <veg/tuple.hpp>

auto main() -> int {
  using namespace veg;
  using U = Uwunion<int, float>;
  VEG_ASSERT(U{0_c, 3}.map([](auto x) { return 2 * x; }) == U{0_c, 6});

  using V = Uwunion<int, int>;
  V v0{0_c, 3};
  V v1{1_c, 4};

  auto fn = tuplify(
    [](auto x) { return 2 * x; },
    [](auto x) { return 3 * x; }
  );
  using F = decltype(fn);

  VEG_ASSERT(VEG_FWD(v0).map_i(F(fn)) == V{0_c, 6});
  VEG_ASSERT(VEG_FWD(v1).map_i(F(fn)) == V{1_c, 12});
}
```

### Visit
```cpp
template <typename Fn, typename Ret = meta::coalesce_t<meta::invoke_result_t<Fn, Ts>...>>
auto Uwunion<Ts...>::visit(Fn fn) && noexcept(nothrow_fn_once<Fn, Ret, Ts> && ...) -> Ret
requires (fn_once<Fn, Ret, Ts> && ...);

template <typename Fn, typename Ret = meta::coalesce_t<meta::invoke_result_t<inner_ith<Fn, Is>, Ts>...>>
auto Uwunion<Ts...>::visit_i(Fn fn) && noexcept(nothrow_fn_once<inner_ith<Fn>, Ret, Ts> && ...) -> Ret
requires (fn_once<Fn, Ret, Ts> && ...);
```
Where `Is = [0, 1, ..., sizeof...(Ts) - 1]`.  
`meta::coalesce_t` checks that the return types are all the same.  
`visit` takes a function object that can be called with any of the union members. Then calls it with the active member to produce the returned value.

`visit_i` takes a tuple-ish (anything that has static `operator[]` indexing) of function objects that can be called with any of the union members. Then calls it with the active member to produce the returned value. This can be used when two `Ts` are equal but different outputs are desired for each one of them.

Example:
```cpp
#include <veg/uwunion.hpp>
#include <veg/tuple.hpp>

auto main() -> int {
  using namespace veg;
  using U = Uwunion<int, float>;
  VEG_ASSERT(U{0_c, 3}.visit([](auto x) { return double(2 * x); }) == 6.0);

  using V = Uwunion<int, int>;
  V v0{0_c, 3};
  V v1{1_c, 4};

  auto fn = tuplify(
    [](auto x) { return 2 * x; },
    [](auto x) { return 3 * x; }
  );
  using F = decltype(fn);

  VEG_ASSERT(VEG_FWD(v0).visit_i(F(fn)) == 6);
  VEG_ASSERT(VEG_FWD(v1).visit_i(F(fn)) == 12);
}
```

# Traits
Implements the [`fmt::Debug<Uwunion<Ts...>>`](Debug) trait: prints the active member.  
Implements the [`cmp::Ord<Uwunion<Ts...>, Uwunion<Us...>>`](Compare) trait and `operator==`: compares the active members if the active index is the same, otherwise compares the indices.  