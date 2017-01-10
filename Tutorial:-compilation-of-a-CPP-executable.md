This section focuses C and C++ languages but most of the information is valid for the other kind of compiled languages.

Let us consider the following example:

```cpp
cat << 'EOF' > foo.cpp
#include "bar.h"
int main() {
    fun();
}
EOF
cat << 'EOF' > bar.h
#pragma once
void fun();
EOF
cat << 'EOF' > bar.cpp
void fun() {}
EOF
```

The command

```bash
nsmake exe foo.cpp
```

will lead to the followind commands:

```bash
g++ -c -o nsmake/build/bar_GHACFECCGGFDGGHA.o bar.cpp
g++ -c -o nsmake/build/foo_AAAEDGEGFHEHBBAA.o foo.cpp
g++ -o nsmake/build/CECEGFEDFEGCEGCF.exe nsmake/build/foo_AAAEDGEGFHEHBBAA.o nsmake/build/bar_GHACFECCGGFDGGHA.o
nsmake/build/CECEGFEDFEGCEGCF.exe
```


(it it's the )

`nsmake` works by "missions" and the default mission for a `.cpp` file is to make an executable (with the dependencies) and run it (by default, if works the same for javascript, python, etc...). "Missions" can be specified using the `-m` flag (`-m help` for a list of possible missions, for instance `-m clean` to clean the `build` and `cmd` dirs) and cover a variety of tasks (creation of a library, minification, run the tests, ...), that can be extended.

As one can see, the dependencies of `foo.cpp` are automatically added. The letters added for the build names are chosen to avoid collision while enabling cohabitation between several versions (e.g. for different flags like levels of optimization, etc...).

To make an executable without running it, one can type

```bash
nsmake -m exe -o foo foo.cpp # -o means "output name"
```
