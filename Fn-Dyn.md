# [Source](https://github.com/kitegi/veg/blob/main/include/veg/fn_dyn.hpp)
```cpp
#include <veg/fn_dyn.hpp>
```
```cpp
template <typename T, usize I>
using inner_ith = decltype(VEG_DECLVAL(T)[Fix<isize{I}>{}]);

namespace fn {
template <bool B, typename T>
struct NoThrowIf;
template <typename T>
using NoThrow = NoThrowIf<true, T>;
template <typename T>
using MayThrow = NoThrowIf<false, T>;

template <typename... Sigs>
struct FnRefDyn { /*...*/ };
template <typename... Sigs>
struct FnMutDyn { /*...*/ };
template <typename A, typename... Sigs>
struct FnDyn { /*...*/ };
} // namespace fn
```
This header provides type erased view and owning function types. These may be used with one or more signatures. The owning version takes an allocator as a template parameter. The type erased objects hold a pointer to the data, and another one to the vtable of function pointers. They additionally define a type alias `VTable`, which is implementation defined.

They take a function object that has a call overload set, or a tuple-ish of function objects (by using the call operator on the result of the indexing operator, i.e., `f[Fix<I>{}](args...)`) that respectively satisfy the given signatures.

A valid signature must match `fn::NoThrowIf<B, auto (Args...) [const&|&|&&] -> Ret>`.  
`FnRefDyn` only takes in `const&` signatures, and `FnMutDyn` only takes `const&` and `&` signatures.  
The trailing `[const&|&|&&]` is the const-ref qualification of the implicit `this` parameter of the generated call functions.

Example:
```cpp
#include <veg/fn_dyn.hpp>
#include <veg/functional/overload.hpp>

using namespace veg;
auto main() -> int {
  using MyFn = fn::FnRefDyn<
    fn::MayThrow<int(int) const&>,
    fn::MayThrow<float(float) const&>>;

  auto t = fn::overload( //
      [](int i) { return 2 * i; },
      [](float f) { return 3 * f; });

  MyFn f{from, ref(t)};

  dbg(f(3));    // prints 6
  dbg(f(6.0F)); // prints 18.0F
}
```
Alternatively:
```cpp
#include <veg/fn_dyn.hpp>

using namespace veg;
auto main() -> int {
  auto t = tuplify( //
      [](int i) { return 2 * i; },
      [](float f) { return 3 * f; });
  using FnRef = fn::FnRefDyn<
      fn::MayThrow<int(int) const&>,
      fn::MayThrow<float(float) const&>>;
  FnRef f{from_i, ref(t)};

  dbg(f(3));    // prints 6
  dbg(f(6.0F)); // prints 18.0F
}
```

# Constraints
```cpp
nothrow_movable<A>
nothrow_move_assignable<A>
```

# Interface
## Destructor
```cpp
FnDyn<A, Sigs...>::~FnDyn() noexcept;
```
Destroy the held object and release the allocation.

## Constructors
### Unsafe raw constructor
```cpp
FnRefDyn<Sigs...>::FnRefDyn(Unsafe /* unsafe */, FromRawParts /* from_raw_parts */, VTable const* vtable, void* data) noexcept;
FnMutDyn<Sigs...>::FnMutDyn(Unsafe /* unsafe */, FromRawParts /* from_raw_parts */, VTable const* vtable, void* data) noexcept;
FnDyn<A, Sigs...>::FnDyn(Unsafe /* unsafe */, FromRawParts /* from_raw_parts */, A alloc, VTable const* vtable, void* data) noexcept;
```
Builds a type erased function object from manually provided [allocator,] vtable and data pointers. When the allocator is provided, the data pointer must be allocated according to the [allocator requirements](Alloc#requirements).
***
### Default constructor
```cpp
FnRefDyn<Sigs...>::FnRefDyn() = default;
FnMutDyn<Sigs...>::FnMutDyn() = default;
FnDyn<A, Sigs...>::FnDyn() = default;
```
Default-constructs the allocator when available, and sets the vtable and data pointers to null.
***
### Converting constructor
```cpp
template <typename T>
FnRefDyn<Sigs...>::FnRefDyn(FromI /* from_i */, Ref<T> t) noexcept;

template <typename T>
FnMutDyn<Sigs...>::FnMutDyn(FromI /* from_i */, RefMut<T> t) noexcept;

template <typename T>
FnRefDyn<A, Sigs...>::FnRefDyn(FromI /* from_i */, A alloc, T t) noexcept(nothrow_movable<T> && alloc::nothrow_alloc<T>);

template <typename FnT, typename T = meta::invoke_result_t<FnT>>
FnRefDyn<A, Sigs...>::FnRefDyn(InPlace<FromI> /* inplace[from_i] */, A alloc, T t) noexcept(nothrow_fn_once<FnT, T> && alloc::nothrow_alloc<T>);
```
Takes a tuple-ish (anything with static `operator[]` indexing) of callable functions, or a function producing such an object and builds the vtable pointer from the corresponding call operations. And holds a pointer to the provided reference, or moves the object into a heap allocation for the owning case.

***
### Copy constructor
```cpp
FnRefDyn<Sigs...>::FnRefDyn(FnRefDyn const&) = default;
FnMutDyn<Sigs...>::FnMutDyn(FnMutDyn const&) = delete;
FnDyn<A, Sigs...>::FnDyn(FnDyn const&) = delete;
```
***
### Move constructor
```cpp
FnRefDyn<Sigs...>::FnRefDyn(FnRefDyn&&) = default;
FnMutDyn<Sigs...>::FnMutDyn(FnMutDyn&&) = default;
FnDyn<A, Sigs...>::FnDyn(FnDyn&&) noexcept;
```
Moves the value and leaves the source object in a null state.

## Getters
```cpp
auto FnDyn<A, Sigs...>::alloc_ref() const noexcept -> Ref<A>;
auto FnDyn<A, Sigs...>::alloc_mut(Unsafe /* unsafe */) noexcept -> RefMut<A>;
```
Get a [mutable] reference to the allocator.
***
```cpp
auto FnRefDyn<Sigs...>::vtable() const noexcept -> VTable const*;
auto FnMutDyn<Sigs...>::vtable() const noexcept -> VTable const*;
auto FnDyn<A, Sigs...>::vtable() const noexcept -> VTable const*;
```
Get the vtable pointer.
***
```cpp
auto FnRefDyn<Sigs...>::ptr() const noexcept -> void const*;
auto FnRefDyn<Sigs...>::ptr_mut() noexcept -> void*;

auto FnMutDyn<Sigs...>::ptr() const noexcept -> void const*;
auto FnMutDyn<Sigs...>::ptr_mut() noexcept -> void*;

auto FnDyn<A, Sigs...>::ptr() const noexcept -> void const*;
auto FnDyn<A, Sigs...>::ptr_mut() noexcept -> void*;
```
Get the data pointer [mutably].
***
```cpp
auto FnRefDyn<Sigs...>::vtable_ref() const noexcept -> Ref<VTable const*>;
auto FnRefDyn<Sigs...>::vtable_mut() noexcept -> RefMut<VTable const*>;

auto FnMutDyn<Sigs...>::vtable_ref() const noexcept -> Ref<VTable const*>;
auto FnMutDyn<Sigs...>::vtable_mut() noexcept -> RefMut<VTable const*>;

auto FnDyn<A, Sigs...>::vtable_ref() const noexcept -> Ref<VTable const*>;
auto FnDyn<A, Sigs...>::vtable_mut() noexcept -> RefMut<VTable const*>;
```
Get a [mutable] reference to the vtable pointer.
***
```cpp
auto FnRefDyn<Sigs...>::data_ref() const noexcept -> Ref<void*>;
auto FnRefDyn<Sigs...>::data_mut() noexcept -> RefMut<void*>;

auto FnMutDyn<Sigs...>::data_ref() const noexcept -> Ref<void*>;
auto FnMutDyn<Sigs...>::data_mut() noexcept -> RefMut<void*>;

auto FnDyn<A, Sigs...>::data_ref() const noexcept -> Ref<void*>;
auto FnDyn<A, Sigs...>::data_mut() noexcept -> RefMut<void*>;
```
Get a [mutable] reference to the data pointer.
