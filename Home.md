`veg` is a c++ utility library with some commonly used vocabulary types, functional utilities, assertion macros and basic struct reflection.

### Goals
 - correctness
 - compile time and runtime performance
 - noexcept correctness
 - being sfinae friendly and providing friendly diagnostics
 - constexpr support (since c++14)

### Non-goals
 - abi stability
 - api stability (until 1.0)
 - compatibility with standard library beyond what is provided for other types. i'm not opposed to the idea, it's just a bunch of work
 - constexpr heap allocations
 - full c++11 constexpr support

# [Vocabulary types](Vocabulary-types)
Various types for general-purpose programming.

# [Utilities](utilities)
Utilities for debugging and comparison operations.

## [fn dyn](fn_dyn)
`#include <veg/fn_dyn.hpp>`  
todo!()

## [functional](functional)
todo!()

## [indexing](indexing)  
`#include <veg/util/index.hpp>`  
`isize` constant indexing types (`Fix<N>`) and a dynamic one (`Dyn`). As well as user defined literals for creating them (e.g., `1_v => Dyn{1}`, `2_c => Fix<2>{}`).
The compile-time constants are used for index accessing in `Tuple` and `Uwunion`.

## [memory](memory)
todo!()

## [type traits](type_traits)
`#include <veg/type_traits/...>`  
Concept-like type traits.

