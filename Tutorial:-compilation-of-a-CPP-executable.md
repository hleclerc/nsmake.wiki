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

If `jsoncpp` was not installed, nsmake will try to do it as root/admin. If you refuse, nsmake will try to install it locally, with the dependencies. Remark: global option `--no-root` allows to automatically refuse root/admin installations.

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

This is the preferred way of dealing with libraries: it allows decluttering of the sources, automatic download, and something between fast and zero configuration for libraries.

These rules (the `.yaml` files) are maintained by the community. **Contributions are very welcome**. Please do not hesitate to send a pull request or a mail to add or correct this stuff !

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

There are several ways to generate and include code with nsmake. By default (i.e. without any plugin), there are rules to generate files named like `($prg $arg0 $arg1 ...).$ext`, and to replace `NSMAKE_CMD(...)` and `NSMAKE_RUN(...)` during preprocessing using generated code.

## Generated files

With

```cpp
cat << 'EOF' > foo.cpp
#include "(my_date.js 'my_val').h"
#include <iostream>
int main() {
    std::cout << my_val << std::endl;
}
EOF
cat << 'EOF' > my_date.js
process.stdout.write( `const char *${ process.argv[ 2 ] } = "${ Date() }";` );
EOF
```

```bash
nsmake run foo.cpp
```

will generate `(my_date.js 'my_val').h` with the compilation date. The generator follows quasi-lisp syntax: first argument is an uri-encoding of the file to be compiled and executed (it can be in any language supported by nsmake). The following arguments are used for the execution. Simple or double quoted arguments are passed directly. Not quoted arguments are considered as uri-encoded "targets" (found using "generators" of nsmake, including of course the "identity" generator which simply looks in the filesystem of the client). It allows to correctly register the dependencies, and use recursively generated files.

Additionally, if the first argument is between quotes, nsmake will consider that it is the script content. In this case the second argument must the extension for the corresponding script.

Complex code generation procedure may lead to very long filenames. To handle this, it is possible to use "aliases", which can be considered as internal symbolic links. Example:

```cpp
cat << 'EOF' > foo.cpp
//// nsmake alias zipped.h (char_repr.js 'fooz' ('bzip2 -c $@' '.sh' foo.cpp)).h
#include "zipped.h"
// -> fooz contains a representation of bzipped foo.txt
EOF
cat << 'EOF' > my_date.js
const fs = require( "fs" );
process.stdout.write( `const unsigned char ${ process.argv[ 2 ] }[] = {${ fs.readFileSync( process.argv[ 3 ] ).toJSON().data }};` );
EOF
```

For more information (syntax, recursive code generation, ...), please look in [information on generic file generation](Generic-file-generation)

## NSMAKE_CMD/NSMAKE_RUN (preprocessing code generation)

and we assume that we have a `foo.gen.h.$lang` file, it will be executed with `foo.gen.h arg1 arg2` as arguments (enabling reuse of the same script for different targets).

Nsmake tests all the needed files to see if they result from code generation. For instance, when it parses a `.cpp` file and finds that this one needs a `foo.h`, it looks if there's a `foo.h.in.py`, a `foo.h.in.cpp`, and so on.... `foo.h.in.xyz` will of course has the priority other a potentially existing `foo.h`. This works of course with all the kinds of files (`.cpp`, ...), included or not.

For code generation, Nsmake solves the following challenges:
* content of generated file can not be considered as prior information. It notably means that the dependencies must be dynamic (cannot be fully known after a first pass) and that content parsing can be interrupted (e.g. if a file needs the content of a generated header, one must interrupt the parsing to generate the file(s) and then it can be resumed).
* nsmake takes care of external modifications. For instance, if a human modifies a generated file (well this is quite frequent notably if after an error a compiler points to generated stuff), nsmake will never overwrite it (unless if use of the `-f` flag), stopping the build if the file is a dependency.

It is possible to include generated code without having to create separated files.

`NSMAKE_CMD( PROG, LANG, ... )` allows for arbitrary compile time substitutions. It takes as parameters the content of a program to generate the code, and optionally, an extension (`.cpp`, `.py`, `.js`, ...) to specify the language and arguments that will be passed to the executable. The extension is optional: if `PROG` is specified without quote, nsmake assumes that it is in the same language than the surrogate source and do not expect a `LANG` argument. `NSMAKE_CMD` will execute the program with a redirected `stdout`.

For example, with

```cpp
// foo.cpp

#define GOOGLE_COORDS( LOCATION ) NSMAKE_CMD( \
    "import json, sys, urllib.parse, urllib.request\n" \
    "url = 'http://maps.google.com/maps/api/geocode/json?address=' + urllib.parse.quote( '" LOCATION "' ) + '&sensor=false'\n" \
    "ans = json.loads( urllib.request.urlopen( url ).read().decode( 'UTF-8' ) )\n" \
    "crd = ans['results'][ 0 ]['geometry']['location']\n" \
    "print( '{ ' + str( crd['lng'] ) + ', ' + str( crd['lat'] ) + ' }' )\n", \
    ".py" \
)

double coords[] = GOOGLE_COORDS( "Paris, France" );
```

nsmake will output a copy of `foo.cpp` in the build dir, with `GOOGLE_COORDS( "Paris, France" )` substituted by `{ 2.3522219, 48.856614 }`.

Of course, nsmake will run the scripts only if necessary, and takes care of the dependencies. For instance, if there is a modification in `urllib/parse.py`, nsmake will consider that the `GOOGLE_COORDS` script will have to be executed again...

`NSMAKE_RUN( FILE, ... )` pursue the same goal than `NSMAKE_CMD` excepted that it takes a file as parameter (that will be compiled/executed by nsmake) + optional additional arguments.

For example:

```cpp
// hexa_corr.cpp
#include <fstream>
#include <vector>
int main( int argc, char * * argv ) {
    std::vector<int> v( 256, atoi( argv[ 2 ] ) );
    for( int i = 0; i < 10; ++i ) v[ '0' + i ] = i;
    for( int i = 0; i <  6; ++i ) v[ 'a' + i ] = 10 + i;
    for( int i = 0; i <  6; ++i ) v[ 'A' + i ] = 10 + i;
    std::ofstream f( argv[ 1 ] );
    f << "{";
    for( int i = 0; i < v.size(); ++i )
        f << v[ i ] << ",";
    f << "}";
}
```

```cpp
int hexa_corr[] = NSMAKE_RUN( "hexa_corr.cpp", -1 /*default value*/ );
```

Of course, the script can be in any language (`.cpp`, `.coffee`, `.py`, ...), provided that it is supported by nsmake (for the `run` "mission").
