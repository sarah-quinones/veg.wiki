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

They take a tuple-ish of function objects (by using the call operator on the result of the indexing operator, i.e., `f[Fix<I>{}](args...)`) that respectively satisfy the given signatures.

A valid signature must match `fn::NoThrowIf<B, auto (Args...) [const&|&|&&] -> Ret>`.  
`FnRefDyn` only takes in `const&` signatures, and `FnMutDyn` only takes `const&` and `&` signatures.  
The trailing `[const&|&|&&]` is the const-ref qualification of the implicit `this` parameter of the generated call functions.

Example usage:
```cpp
#include <veg/fn_dyn.hpp>

auto main() -> int {
  using namespace veg;

  auto t = tuplify( //
      [](int i) { return 2 * i; },
      [](float f) { return 3 * f; });
  using FnRef = fn::FnRefDyn<
      fn::MayThrow<int(int) const&>,
      fn::MayThrow<float(float) const&>>;
  FnRef f{from, ref(t)};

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
## Constructors
### Unsafe raw constructor
```cpp
template <typename... Sigs>
FnRefDyn<Sigs...>::FnRefDyn(Unsafe /* unsafe */, FromRawParts /* from_raw_parts */, VTable const* vtable, void* data) noexcept;

template <typename... Sigs>
FnMutDyn<Sigs...>::FnMutDyn(Unsafe /* unsafe */, FromRawParts /* from_raw_parts */, VTable const* vtable, void* data) noexcept;

template <typename A, typename... Sigs>
FnDyn<A, Sigs...>::FnDyn(Unsafe /* unsafe */, FromRawParts /* from_raw_parts */, A alloc, VTable const* vtable, void* data) noexcept;
```
Builds a type erased function object from manually provided [allocator,] vtable and data pointers. When the allocator is provided, the data pointer must be allocated according to the [allocator requirements](Alloc#requirements).
***
### Default constructor
```cpp
template <typename... Sigs>
FnRefDyn<Sigs...>::FnRefDyn() = default;

template <typename... Sigs>
FnMutDyn<Sigs...>::FnMutDyn() = default;

template <typename A, typename... Sigs>
FnDyn<A, Sigs...>::FnDyn() = default;
```
Default-constructs the allocator when available, and sets the vtable and data pointers to null.
***
### Converting constructor
```cpp
template <typename... Sigs>
template <typename T>
FnRefDyn<Sigs...>::FnRefDyn(From /* from */, Ref<T> t) noexcept;

template <typename... Sigs>
template <typename T>
FnMutDyn<Sigs...>::FnMutDyn(From /* from */, RefMut<T> t) noexcept;

template <typename A, typename... Sigs>
template <typename T>
FnRefDyn<A, Sigs...>::FnRefDyn(From /* from */, A alloc, T t) noexcept(nothrow_movable<T> && alloc::nothrow_alloc<T>);

template <typename A, typename... Sigs>
template <typename FnT, typename T = meta::invoke_result_t<FnT>>
FnRefDyn<A, Sigs...>::FnRefDyn(InPlace<From> /* inplace[from] */, A alloc, T t) noexcept(nothrow_fn_once<FnT, T> && alloc::nothrow_alloc<T>);
```
Builds the vtable pointer from the corresponding call operations. And holds a pointer to the provided reference, or moves the object into a heap allocation for the owning case.

## Getters
```cpp
template <typename A, typename... Sigs>
auto FnDyn<A, Sigs...>::alloc_ref() const noexcept -> Ref<A>;
template <typename A, typename... Sigs>
auto FnDyn<A, Sigs...>::alloc_mut(Unsafe /* unsafe */) noexcept -> RefMut<A>;
```
Get a [mutable] reference to the allocator.
***
```cpp
template <typename... Sigs>
auto FnRefDyn<Sigs...>::vtable() const noexcept -> VTable const*;
template <typename... Sigs>
auto FnMutDyn<Sigs...>::vtable() const noexcept -> VTable const*;
template <typename A, typename... Sigs>
auto FnDyn<A, Sigs...>::vtable() const noexcept -> VTable const*;
```
Get the vtable pointer.
***
```cpp
template <typename... Sigs>
auto FnRefDyn<Sigs...>::ptr() const noexcept -> void const*;
template <typename... Sigs>
auto FnRefDyn<Sigs...>::ptr_mut() noexcept -> void*;

template <typename... Sigs>
auto FnMutDyn<Sigs...>::ptr() const noexcept -> void const*;
template <typename... Sigs>
auto FnMutDyn<Sigs...>::ptr_mut() noexcept -> void*;

template <typename A, typename... Sigs>
auto FnDyn<A, Sigs...>::ptr() const noexcept -> void const*;
template <typename A, typename... Sigs>
auto FnDyn<A, Sigs...>::ptr_mut() noexcept -> void*;
```
Get the data pointer [mutably].
***
```cpp
template <typename... Sigs>
auto FnRefDyn<Sigs...>::vtable_ref() const noexcept -> Ref<VTable const*>;
template <typename... Sigs>
auto FnRefDyn<Sigs...>::vtable_mut() noexcept -> RefMut<VTable const*>;

template <typename... Sigs>
auto FnMutDyn<Sigs...>::vtable_ref() const noexcept -> Ref<VTable const*>;
template <typename... Sigs>
auto FnMutDyn<Sigs...>::vtable_mut() noexcept -> RefMut<VTable const*>;

template <typename A, typename... Sigs>
auto FnDyn<A, Sigs...>::vtable_ref() const noexcept -> Ref<VTable const*>;
template <typename A, typename... Sigs>
auto FnDyn<A, Sigs...>::vtable_mut() noexcept -> RefMut<VTable const*>;
```
Get a [mutable] reference to the vtable pointer.
***
```cpp
template <typename... Sigs>
auto FnRefDyn<Sigs...>::data_ref() const noexcept -> Ref<void*>;
template <typename... Sigs>
auto FnRefDyn<Sigs...>::data_mut() noexcept -> RefMut<void*>;

template <typename... Sigs>
auto FnMutDyn<Sigs...>::data_ref() const noexcept -> Ref<void*>;
template <typename... Sigs>
auto FnMutDyn<Sigs...>::data_mut() noexcept -> RefMut<void*>;

template <typename A, typename... Sigs>
auto FnDyn<A, Sigs...>::data_ref() const noexcept -> Ref<void*>;
template <typename A, typename... Sigs>
auto FnDyn<A, Sigs...>::data_mut() noexcept -> RefMut<void*>;
```
Get a [mutable] reference to the data pointer.