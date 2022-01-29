# [Source](https://github.com/kitegi/veg/blob/main/include/veg/uwunion.hpp)
```cpp
#include <veg/uwunion.hpp>
```

```cpp
namespace veg {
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

  u[0_c]; // inactive member access is a runtime error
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
Uwunion<Ts...>::Uwunion(Fix<I>, Ts[I] arg) noexcept(nothrow_movable<Ts[I]>);

template <typename T, isize I = position_of<T, Ts...>>
Uwunion<Ts...>::Uwunion(Tag<T>, Ts[I] arg) noexcept(nothrow_movable<Ts[I]>);

template <typename I, typename Fn>
Uwunion<Ts...>::Uwunion(InPlace<Fix<I>> /* inplace[Fix<I>{}] */ , Fn fn) noexcept(nothrow_fn_once<Fn, Ts[I]>)
requires fn_once<Fn, Ts[I]>;

template <typename T, typename I = position_of<T, Ts...>, typename Fn>
Uwunion<Ts...>::Uwunion(InPlace<Tag<T>> /* inplace[Tag<T>{}] */, Fn fn) noexcept(nothrow_fn_once<Fn, Ts[I]>)
requires fn_once<Fn, Ts[I]>;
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
### Copy Assignment
```cpp
auto Uwunion<Ts...>::operator=(Uwunion const&)& noexcept((nothrow_copyable<Ts> && nothrow_copy_assignable<Ts>) && ...) -> Uwunion&
requires ((copyable<Ts> && copy_assignable<Ts>) && ...)
```
If the active members of the source and destination are the same, performs copy assignment from the source to the destination. Otherwise, destroys the active member and copy-constructs the member from the source to the destination.

***
### Move Assignment
```cpp
auto Uwunion<Ts...>::operator=(Uwunion &&)& noexcept((nothrow_movable<Ts> && nothrow_move_assignable<Ts>) && ...) -> Uwunion&
requires ((movable<Ts> && move_assignable<Ts>) && ...)
```
If the active members of the source and destination are the same, performs move assignment from the source to the destination. Otherwise, destroys the active member and move-constructs the member from the source to the destination.
***

## Uwunion Interface
