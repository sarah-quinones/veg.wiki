# [Source](https://github.com/kitegi/veg/blob/main/include/veg/option.hpp)
```cpp
#include <veg/option.hpp>
```
```cpp
namespace veg {
template <typename T>
struct Option { /*...*/ };

template <typename T>
auto some(T) -> Option<T>;

inline constexpr struct None {} none;
} // namespace veg
```
`Option<T>` is a type that may or may not hold a `T`.

# Interface
## Constructors
### Default/None constructor
```cpp
Option<T>::Option(None /* none */) noexcept;
Option<T>::Option() noexcept;
```
Initializes the object in a valueless state.
***
### Some constructor
```cpp
Option<T>::Option(Some /* some */, T value) noexcept;

template <typename Fn>
Option<T>::Option(InPlace<Some> /* inplace[some] */, Fn fn) noexcept(nothrow_fn_once<Fn, T>);
```
Initializes the object with the given value, or by invoking the given function object.
***
### Copy constructor
todo!()
***
### Move constructor
todo!()