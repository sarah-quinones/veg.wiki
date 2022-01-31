# [Source](https://github.com/kitegi/veg/blob/main/include/veg/slice.hpp)
```cpp
#include <veg/slice.hpp>
```
```cpp
namespace veg {

template <typename T>
struct Slice { /*...*/ };
template <typename T>
struct SliceMut { /*...*/ };
template <typename T, isize N>
struct Array { T _[usize{N}]; };

} // namespace veg
```

A lightweight wrapper around a pointer and a size, representing a contiguous range of objects in memory.

# Interface
## Constructors
### Raw unsafe constructor
```cpp
Slice<T>::Slice(Unsafe /* unsafe */, FromRawParts /* from_raw_parts */, T const* data, isize count) noexcept;
SliceMut<T>::SliceMut(Unsafe /* unsafe */, FromRawParts /* from_raw_parts */, T const* data, isize count) noexcept;
```
Builds a slice from a pointer and a size
### Copy/move constructor
```cpp
Slice<T>::Slice(Slice const&) = default;
SliceMut<T>::SliceMut(Slice const&) = delete;
Slice<T>::Slice(Slice&&) = default;
SliceMut<T>::SliceMut(Slice&&) = default;
```
Trivial constructors.
***
## Getters
### Pointer
```cpp
auto Slice<T>::ptr() const noexcept -> T const*;
auto SliceMut<T>::ptr() const noexcept -> T const*;
auto SliceMut<T>::ptr_mut() noexcept -> T*;
```
Get the stored [mutable] array pointer.
***
### Length
```cpp
auto Slice<T>::len() const noexcept -> isize;
auto SliceMut<T>::len() const noexcept -> isize;
```
Get the stored array length.
***
## Slice Interface
### Access
```cpp
auto Slice<T>::operator[](isize index) const noexcept -> T const&;
auto SliceMut<T>::operator[](isize index) const noexcept -> T const&;
auto SliceMut<T>::operator[](isize index) noexcept -> T&;
```
Get a [mutable] reference the element at the given index. Panics if the index is out of bounds.
***
### Unchecked access
```cpp
auto Slice<T>::get_unchecked(Unsafe /* unsafe */, isize index) const noexcept -> Ref<T>;
auto SliceMut<T>::get_unchecked(Unsafe /* unsafe */, isize index) const noexcept -> Ref<T>;
auto SliceMut<T>::get_mut_unchecked(Unsafe /* unsafe */, isize index) noexcept -> RefMut<T>;
```
Get a [mutable] reference the element at the given index. Results in undefined behavior if the index is out of bounds.
***
### As bytes
```cpp
auto Slice<T>::as_bytes() const noexcept -> Slice<unsigned char>;
auto SliceMut<T>::as_bytes() const noexcept -> Slice<unsigned char>;
auto SliceMut<T>::as_mut_bytes() noexcept -> SliceMut<unsigned char>;
```
Get a slice of the underlying object bytes.
### Split
```cpp
auto Slice<T>::split_at(isize idx) const noexcept -> Tuple<Slice<T>, Slice<T>>;
auto SliceMut<T>::split_at(isize idx) const noexcept -> Tuple<Slice<T>, Slice<T>>;
auto SliceMut<T>::split_at_mut(isize idx) noexcept -> Tuple<SliceMut<T>, SliceMut<T>>;
```
Get two slices, the first one from the beginning of `*this` until the given index (exclusive), and the second one from the index until the end of `*this`.

# Traits
Implements the [`fmt::Dbg<Slice[Mut]<T>>`](Debug) trait: prints the pointed-to values.  
Implements the [`cmp::Ord<Slice[Mut]<T>, Slice[Mut]<U>>`](Compare) trait and `operator==`: compares the pointed-to values lexicographically.