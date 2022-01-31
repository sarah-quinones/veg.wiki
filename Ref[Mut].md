# [Source](https://github.com/kitegi/veg/blob/main/include/veg/ref.hpp)
```cpp
#include <veg/ref.hpp>
```

```cpp
namespace veg {

template <typename T>
struct Ref { /*...*/ };
template <typename T>
struct RefMut { /*...*/ };

template <typename T>
auto ref(T const&) noexcept -> Ref<T>;
template <typename T>
auto mut(T&&) noexcept -> RefMut<remove_cvref_t<T>>;

} // namespace veg
```

Lightweight wrapper around a dereferenceable pointer.

Example:
```cpp
#include <veg/ref.hpp>

auto main() -> int {
  using namespace veg;
  auto x = 3;
  ref(x); // Ref<int>
  mut(x); // RefMut<int>
}
```

# Interface
```cpp
auto RefMut<T>::as_const() const noexcept -> Ref<T>;
```
Get a const reference from a mutable one.
***
```cpp
auto Ref<T>::get() const noexcept -> T&;
auto Ref<T>::operator*() const noexcept -> T&;
auto Ref<T>::operator->() const noexcept -> T*;

auto RefMut<T>::get() noexcept -> T&;
auto RefMut<T>::operator*() noexcept -> T&;
auto RefMut<T>::operator->() noexcept -> T*;
```
Get the inner pointer as a reference.

# Traits
Implements the [`fmt::Debug<Ref<T>>`](Debug) trait: prints the pointed-to value.  
Implements the [`cmp::Ord<Ref<T>, Ref<U>>`](Compare) trait and `operator==`: compares the pointed-to values.