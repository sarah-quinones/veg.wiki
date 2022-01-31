# [Source](https://github.com/kitegi/veg/blob/main/include/veg/box.hpp)
```cpp
// From header
#include <veg/box.hpp>
```

```cpp
template <
  typename T,
  typename A,
  bool NOTHROW_COPY = nothrow_copyable<T> && nothrow_copy_assignable<T>>
struct veg::memory::BoxIncomplete { /*...*/ };

template <typename T, typename A = mem::SystemAlloc>
struct veg::Box: BoxIncomplete<T, A> { using BoxIncomplete<T, A>::BoxIncomplete; /*...*/ };
```

A heap allocated smart pointer type that accepts a type `T` and allocator `A` template parameters.
`BoxIncomplete` may be used with incomplete `T`, so `NOTHROW_COPY` tells whether the type `T` may throw exceptions while being copied. This is used to determine the exception specification of `BoxIncomplete`'s copy operations. It needs to be manually specified when used with an incomplete type, but will be statically asserted later in a context where the type is complete, to prevent programmer error.

`BoxIncomplete` is always copyable and copy-assignable. If those operations are odr-used when `T` or `A` isn't copyable, the program is ill-formed. `Box`'s copy constructor and assignment operator are SFINAE-friendly.

# Constraints
```cpp
nothrow_movable<A>
nothrow_move_assignable<A>
NOTHROW_COPY == (nothrow_copyable<T> && nothrow_copy_assignable<T>) /* in a context where the type is complete */
```

# Interface
`Box` and `BoxIncomplete` share the same constructors and interface, so `BoxIncomplete`'s interface is omitted here for brevity.

## Destructor
```cpp
template <typename T, typename A>
Box<T, A>::~Box() noexcept;
```
Destroys the inner value and frees the allocation if the pointer is not null.
***

## Constructors
### Unsafe raw constructor
```cpp
template <typename T, typename A>
Box<T, A>::Box(Unsafe /* unsafe */, FromRawParts /* from_raw_parts */, A alloc, T* ptr) noexcept;
```
Builds a box from an allocator and a null pointer or a pointer to an allocated object. The pointer must be allocated according to the [allocator requirements](Alloc#requirements).  

Example:
```cpp
#include <veg/box.hpp>

auto main() -> int {
  using namespace veg;
  // create an instance of our allocator
  auto alloc = mem::SystemAlloc{};
  // allocate memory for the data
  auto ptr = mem::Alloc<mem::SystemAlloc>::alloc(
    mut(alloc),
    mem::Layout{sizeof(int), alignof(int)}
  ).data;
  // emplace object in the allocated memory
  mem::construct_at(ptr, 3);

  // move it all inside a Box
  auto b = Box<int>{unsafe, from_raw_parts, VEG_FWD(alloc), ptr};
  VEG_ASSERT(b.ptr() == ptr);
  VEG_ASSERT(*b == 3);
}
```
***
### Default constructor
```cpp
template <typename T, typename A>
Box<T, A>::Box() noexcept(nothrow_constructible<A>);
```
Builds a box from a default constructed allocator and a null pointer.  

Example:
```cpp
#include <veg/box.hpp>

auto main() -> int {
  using namespace veg;
  auto b = Box<int>{};
  VEG_ASSERT(b.ptr() == nullptr);
}
```
***
### Alloc constructor
```cpp
template <typename T, typename A>
Box<T, A>::Box(FromAlloc /* from_alloc */, A alloc) noexcept;
```
Builds a box from an allocator and a null pointer.  

Example:
```cpp
#include <veg/box.hpp>

auto main() -> int {
  using namespace veg;
  auto b = Box<int>{from_alloc, mem::SystemAlloc{}};
  VEG_ASSERT(b.ptr() == nullptr);
}
```
***
### Alloc and value constructor
```cpp
template <typename T, typename A>
Box<T, A>::Box(FromAllocAndValue /* from_alloc_and_value */, A alloc, T value) noexcept(nothrow_movable<T> && alloc::nothrow_alloc<A>);
```
Builds a box from an allocator and a value. `alloc` is used to allocate the memory and `value` is moved into it.  

Example:
```cpp
#include <veg/box.hpp>

auto main() -> int {
  using namespace veg;
  auto b = Box<int>{from_alloc_and_value, mem::SystemAlloc{}, 3};
  VEG_ASSERT(b.ptr() != nullptr);
  VEG_ASSERT(*b == 3);
}
```
***
### Copy constructor
```cpp
explicit Box(Box const& rhs) noexcept(
  nothrow_copyable<A> &&
  nothrow_copyable<T> &&
  alloc::nothrow_alloc<A>
)
requires (copyable<A> && copyable<T>);
```
Copies the allocator and value from `rhs`.
***
### Move constructor
```cpp
Box(Box&& rhs) noexcept(nothrow_copyable<A> && nothrow_copyable<T>);
```
Moves the allocator and pointer from `rhs`, which is left in an empty state.
***

## Assignment
### Copy assignment operator
```cpp
auto operator=(Box const& rhs) noexcept(
  nothrow_copyable<A> &&
  nothrow_copyable<T> &&
  nothrow_copy_assignable<T> &&
  alloc::nothrow_alloc<A>
) -> Box&
requires (copy_assignable<A>);
```
Copies the allocator and value from `rhs`. This may reuse `*this`'s allocation if the allocators compare equal.
***
### Move assignment operator
```cpp
auto operator=(Box&& rhs) noexcept -> Box&;
```
Moves the allocator and pointer from `rhs`, which is left in an empty state.
***
## Getters
### Alloc ref getters
```cpp
auto alloc_ref() const noexcept -> Ref<A>;
auto alloc_mut(Unsafe) noexcept -> RefMut<A>;
```
Returns a [mutable] reference to the allocator.
***
### Internal pointer ref getters
```cpp
auto data_ref() const noexcept -> Ref<T const*>;
auto data_mut(Unsafe) noexcept -> RefMut<T*>;
```
Returns a [mutable] reference to the stored pointer.
***
### Pointer getters
```cpp
auto ptr() const noexcept -> T const*;
auto ptr_mut() noexcept -> T*;
auto operator->() const noexcept -> T const*;
auto operator->() noexcept -> T*;
auto operator*() const noexcept -> T const&;
auto operator*() noexcept -> T&;
```
Returns the [mutable] stored pointer.
For the `operator*` and `operator->` overloads, the program panics if the pointer is null.

# Helper free functions
```cpp
template <typename T, typename A>
auto box_with_alloc(A alloc, T val) noexcept(alloc::nothrow_alloc<A> && nothrow_movable<T>) -> Box<T, A>
requires (
  nothrow_movable<A> &&
  nothrow_move_assignable<A> &&
  alloc::alloc<A>
);
```
Uses the alloc and value constructor and forwards the arguments.
***
```cpp
template <typename T>
auto box(T val) noexcept(nothrow_movable<T>) noexcept(nothrow_movable<T>) -> Box<T>;
```
Uses the alloc and value constructor and forwards the argument, with a default constructed allocator of type `mem::SystemAlloc`.

# Traits
Implements the [`fmt::Debug<Box<T, A>>`](Debug) trait: prints the contained value.  
Implements the [`cmp::Ord<Box<T, A0>, Box<U, A1>>`](Compare) trait and `operator==`: compares the contained value. An empty `Box` compares less than a non-empty `Box`.  
