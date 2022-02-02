```cpp
#include <veg/util/dbg.hpp>
```

```cpp
namespace veg::fmt {

struct BufferMut {
  /* ... */

  BufferMut(BufferMut const&) = delete;
  auto operator=(BufferMut const&) -> BufferMut& = delete;

  BufferMut(BufferMut&&) = default;
  auto operator=(BufferMut&&) -> BufferMut& = default;

  void reserve(usize new_cap) noexcept;
  void resize(usize new_len) noexcept;
  void insert(usize pos, char const* data, usize len) noexcept;
  void insert_newline(usize pos) noexcept;

  template <usize N>
  void append_literal(char const (&data)[N]);

  void append_ln();

  auto data() const noexcept -> char* = 0;
  auto size() const noexcept -> usize = 0;
};

template <typename T>
struct Debug {
  template <typename T>
  static void to_string(BufferMut out, Ref<T> arg) noexcept;
};
} // namespace veg
```
The `Debug` trait controls how an object is displayed for debug purposes. This trait is implemented for all library vocabulary types, aside from type-erased ones.
