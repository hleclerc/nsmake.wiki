This section focuses C and C++ languages but most of the information is valid for other compiled languages taken into account by nsmake.

<!-- TOC -->

- [A simple executable](#a-simple-executable)
- [External libraries](#external-libraries)
    - [Example](#example)
    - [How it works](#how-it-works)
- [Flags](#flags)
    - [Cmd line](#cmd-line)
    - [Sources](#sources)
        - [Example](#example)
        - [Current flags](#current-flags)
- [Code generation](#code-generation)

<!-- /TOC -->

# A simple executable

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
nsmake exe -o foo foo.cpp
```

will lead to an output like:

```bash
g++ -o ~/.nsmake/build/foo.o -c foo.cpp
g++ -o ~/.nsmake/build/bar.o -c bar.cpp
g++ -o foo ~/.nsmake/build/foo.o ~/.nsmake/build/bar.o
```

(if it's the first time nsmake is run, you will also see the compilation of the services for C/C++ parsing)

`nsmake` works by "missions". Here `exe` means "make an executable" (with the dependencies). The mission `run` makes the same thing, and run the resulting executable (in this case, forcing the output name is not needed). To build a library, you can use the mission `lib`, etc... To get a list of current mission types, you can type `nsmake --help`. To get help on a particular mission (specific arguments, ...), `nsmake $mission --help`.

As one can see, the dependencies of `foo.cpp` are automatically added (it was not necessary to create a file to specify that the symbols of `bar.cpp` are needed). Moreover, build names are "secured": cohabitation between several versions (e.g. for different levels of debugging, optimization, etc...) of an output file is possible.

# External libraries

## Example

With

```cpp
cat << 'EOF' > baz.cpp
#include <json/json.h>
int main() {
    Json::Value val( Json::objectValue );
    val[ "smurf" ] = 17;
}
EOF
```

the command

```bash
nsmake run baz.cpp
```

will lead to an output like:

```bash
g++ -o ~/.nsmake/build/baz.o -c baz.cpp -I/usr/include/jsoncpp
g++ -o ~/.nsmake/build/baz.exe ~/.nsmake/build/baz.o -ljsoncpp
./baz.exe
```

If `jsoncpp` was not installed, nsmake will try to do it as root/admin. If you refuse, nsmake will try to install it locally, with the dependancies. Remark: global option `--no-root` allows to automatically refuse root/admin installations.

## How it works

During parsing, nsmake looks if includes are repertoried in `[$nsmake_install_dir,$cwd/nsmake]/rules/cpp/*.yaml`. Content of these files are like:

```yaml
includes: [ libbreak/smurf.h ] # list of triggering includes
flag_sets: # used flags are the first with a matching `system`
  - systems:   [ win32 ] # system correspond to node's `os.platform()` or to distribution (see below)
    inc_paths: [ ext/libbreak/include ]
    lib_paths: [ ext/libbreak/lib ]
    lib_names: [ break, smurf ]
  - systems:   [] # void list means "works for all systems"
    ... # the same kinds of flags
load_sets: # all load_sets are tested, until one is working
  - systems: [ "Ubuntu Linux >= 12.04", Debian ] # it is possible to use <, >, >=, <= or == to specify a release range (distribution and release is obtained using the excellent npm package 'getos')
    command: apt-get install libsmurf
    root   : true # will be run using pkexec (if no '--no-root' flag)
  - systems: [ win32 ]
    command: ...
    shell  : powershell # by default on windows, shell is "cmd.exe"
    admin  : true
  - systems: []
    prerequ: [ cmake, cxx ] # to say that some stuff is needed before launching the command. prerequ are defined in `[$nsmake_install_dir,$cwd/nsmake]/rules/prerequ/*.yaml` files, 
    command: "git clone ... &&
              cd ... &&
              cmake -DINSTALL_DIR=`pwd`/ext/libsmurf &&
              make install"
```

Remark: `load_sets` is used only if nsmake does not find the include if the filesystem. `flag_sets` is used in all the case (notably to find the include, if there are some `include_paths` in it).

This is the prefered way of dealing with libraries: it allows uncluttering of the sources, automatic download and something between fast and zero configuration when library flags are common.

These rules (the `.yaml` files) are maintained by the community. **Contributions are very welcome**. Please do not hesitate to send a pull request to add or correct stuff for libraries !

# Flags

Compilation and link flags can also be specified manually. They can be global or defined for a sub-tree.

## Cmd line

For instance, `nsmake run -O3 xyz.cpp` will set optimization level at 3 by default. As can be seen using `nsmake --help`, some compilation and link flags are taken into account natively by nsmake. Specific flags can be passed directly using `--cpp-flag`/`--c-flag`/`--ld-flag`/... they are followed by *uri encoded* list of flags, separated by spaces. For instance `nsmake run --cpp-flag -fprofile-generate --ld-flag "--a-flag uri%20encoded%20stuff"` will send `-fprofile-generate` to the compiler and `["--a-flag", "uri encoded stuff"]` to the linker.

## Sources

Flags can also be specified in sources. The parser of nsmake is fully conformant, meaning that you can use `#ifdef`, `#include MACRO`, `#if` (e.g. with defined POSIX/...)etc... for conditionnal configuration. 

Flags are preceded by `//// nsmake`.

### Example

In

```cpp
#if defined __GNUC__
//// nsmake cpp_flag -Wextra
#endif
//// nsmake obj_name ../foo_impl.cpp
//// nsmake global inc_path ../my_lib
```

Gnu compilers (gcc/clang/...) will use the `-Wextra` flag.

`obj_name` means that we need the symbol from the file given in arg (in any language supported by nsmake for compilation). `obj_name` can be used when information in the source tree (e.g. a `.cpp` aside an included `.h`) is not complete enough for nsmake (if there's no rule to find `obj_name` automatically).

`inc_path` act as the `-I` flag. As every `//// nsmake` flags, it can be `global` or not. In this case, the include path will be added for the current file, and for the files that will be read after this one. 

### Current flags

Here is a list of current nsmake flags supported in C/C++/Cuda source code:
* alias: add an internal symbolic link (see [Code generation](#code-generation) below).
* inc_path: add an include path.
* cpp_flag: add a flag for the compiler.
* lib_path: add a library path for linker (same as `-L`).
* lib_name: add a library name for the linker (same as `-l`).
* obj_name: compiler and link with the file specified in argument.
* cxx_name: name of the compiler.
* ld_name: name of the linker.
* ar_name: name of the archiver.

# Code generation

TODO: coherence des noms, erreur si interruption
