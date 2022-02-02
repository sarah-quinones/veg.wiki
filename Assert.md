# [Source](https://github.com/kitegi/veg/blob/main/include/veg/util/assert.hpp)

```cpp
#include <veg/util/assert.hpp>
```
```cpp
#define VEG_ASSERT(...) /* ... */
#define VEG_EXPECT(...) /* ... */
#define VEG_ASSERT_ALL_OF(...) /* ... */
#define VEG_EXPECT_ALL_OF(...) /* ... */

#ifdef NDEBUG
#define VEG_DEBUG_ASSERT(...) ((void)(0))
#define VEG_DEBUG_EXPECT(...) ((void)(0))
#define VEG_DEBUG_ASSERT_ALL_OF(...) ((void)(0))
#define VEG_DEBUG_EXPECT_ALL_OF(...) ((void)(0))
#else
#define VEG_DEBUG_ASSERT(...) VEG_ASSERT(__VA_ARGS__)
#define VEG_DEBUG_EXPECT(...) VEG_EXPECT(__VA_ARGS__)
#define VEG_DEBUG_ASSERT_ALL_OF(...) VEG_ASSERT_ALL_OF(__VA_ARGS__)
#define VEG_DEBUG_EXPECT_ALL_OF(...) VEG_EXPECT_ALL_OF(__VA_ARGS__)
#endif
```

`ASSERT` and `EXPECT` macros for precondition checks and debugging. The `ASSERT` variants terminate on error, while the `EXPECT` variants print an error message and resume execution.  
When asserting a comparison operator, tries to print the operands of the comparison using the [`fmt::Debug`](Debug) trait.

### Assert
```cpp
#define VEG_ASSERT(...) /* ... */
#define VEG_EXPECT(...) /* ... */
```
Check that a condition holds. If the condition is of the form `a OP b` where `OP` is a comparison operator, `a` and `b` are printed if the condition fails.

Example:
```cpp
#include <veg/util/assert.hpp>

auto main() -> int {
  int x = 1;
  int y = 2;

  VEG_EXPECT(x == x); // checks that the condition is true and resumes execution
  VEG_ASSERT(x == x); // checks that the condition is true and resumes execution

  VEG_EXPECT(x == y); // finds that the condition is false and resumes execution
  VEG_ASSERT(x == y); // finds that the condition is false and aborts the program
}
```

### Multi assert
```cpp
#define VEG_ASSERT_ALL_OF(...) /* ... */
#define VEG_EXPECT_ALL_OF(...) /* ... */
```
Check that multiple conditions hold. If any of them fails the assertion fails. If some condition is of the form `a OP b` where `OP` is a comparison operator, `a` and `b` are printed if the condition fails.

```cpp
#include <veg/util/assert.hpp>

auto main() -> int {
  int x0 = 1;
  int x1 = 2;

  int y0 = 3;
  int y1 = 4;

  VEG_EXPECT_ALL_OF(
    (x0 == x0),
    (x1 == x1)
  ); // checks that the conditions are true and resumes execution

  VEG_ASSERT_ALL_OF(
    (x0 == x0),
    (x1 == x1)
  ); // checks that the condition is true and resumes execution

  VEG_EXPECT_ALL_OF(
    (x0 == y0),
    (x1 == y1)
  ); // finds that the conditions are false and resumes execution

  VEG_ASSERT_ALL_OF(
    (x0 == y0),
    (x1 == y1)
  ); // finds that the conditions are false and aborts the program
}
```
