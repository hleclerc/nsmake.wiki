## Features

* launch a generation/compilation/link/test phase with automatic handling of flags, downloads, ... in one line. It's an encouragement to make test. You don't have to configure anything: you write your code, and `nsmake gtest my_test.cpp` will do the rest.
* support for glob patterns (as e.g. `/**/...`)
* automatic installation of missing tools

## Example

With a file `foo.cpp` containing

```C++
#include <gtest/gtest.h>

TEST(foo,bar) {
    EXPECT_EQ( 0, 0 );
}
```

the command `nsmake gtest ex.cpp`

```
# (installation of missing stuff)
g++ -o ~/.nsmake/build/ex.gtest.o -c ~/.nsmake/build/ex.gtest.cpp -Iext/googletest/install/include
g++ -o ~/.nsmake/build/ex.o -c ~/ex_react/ex.cpp -I~/ex_react/ext/googletest/install/include
g++ -o ~/.nsmake/build/ex.gtest.exe ~/.nsmake/build/ex.gtest.o ~/.nsmake/build/ex.o -lgtest -lpthread -Lext/googletest/install/lib
~/.nsmake/build/ex.gtest.exe
[==========] Running 1 test from 1 test case.
[----------] Global test environment set-up.
[----------] 1 test from foo
[ RUN      ] foo.bar
[       OK ] foo.bar (0 ms)
[----------] 1 test from foo (0 ms total)

[----------] Global test environment tear-down
[==========] 1 test from 1 test case ran. (0 ms total)
[  PASSED  ] 1 test.
```
