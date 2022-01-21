# [Source](https://github.com/kitegi/veg/blob/main/include/veg/fn_dyn.hpp)
```cpp
#include <veg/fn_dyn.hpp>
```
```cpp
template <typename... Sigs>
struct FnRefDyn { /*...*/ };
template <typename... Sigs>
struct FnMutDyn { /*...*/ };
template <typename A, typename... Sigs>
struct FnDyn { /*...*/ };
```
This header provides type erased view and owning function types. These may be used with one or more signatures. The owning version takes an allocator as a template parameter.

# Constraints
```cpp
nothrow_movable<A>
nothrow_move_assignable<A>
```

# Interface
## Constructors
```cpp
template <typename... Sigs>
FnRefDyn<Sigs...>::FnRefDyn(Unsafe /* unsafe */, FromRawParts /* from_raw_parts */, VTable vtable, void* data) noexcept;

template <typename... Sigs>
FnMutDyn<Sigs...>::FnMutDyn(Unsafe /* unsafe */, FromRawParts /* from_raw_parts */, VTable vtable, void* data) noexcept;

template <typename... Sigs>
FnDyn<Sigs...>::FnDyn(Unsafe /* unsafe */, FromRawParts /* from_raw_parts */, A alloc, VTable vtable, void* data) noexcept;
```