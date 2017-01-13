This section focuses C and C++ languages but most of the information is valid for other compiled languages taken into account by nsmake.

<!-- TOC -->

- [A simple executable](#a-simple-executable)
- [External libraries](#external-libraries)
    - [Example](#example)
    - [Where is the information ?](#where-is-the-information-)
- [Flags](#flags)
    - [Cmd line](#cmd-line)
    - [Sources](#sources)
- [Code generation](#code-generation)
    - [Generated files](#generated-files)
    - [Inline code generation (NSMAKE_CMD/NSMAKE_RUN)](#inline-code-generation-nsmake_cmdnsmake_run)
- [Follow up](#follow-up)

<!-- /TOC -->

# A simple executable

Let us consider the following example:

**./foo.cpp**
```c
#include "bar.h"
int main() {
    fun();
}
```

**./bar.h**
```c
#pragma once
void fun();
```

**./bar.cpp**
```c
void fun() {}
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

> If it's the first nsmake run, you will also see the commands for the compilation of the services needed for C++ parsing

As one can see, the dependencies of `foo.cpp` are automatically added (it was not necessary to create a file to specify that the symbols of `bar.cpp` are needed). Besides, build names are "secured": cohabitation of several versions of an output file is possible (e.g. for different levels of debugging, optimization, etc...).

`nsmake` works by "missions". `exe` means "make an executable" (with the dependencies). The mission `run` makes the same thing and then run the resulting executable (in this case, specifying/forcing the output name is not necessary). To build a library, you can use the mission `lib`, and so on... To get a list of current mission types, you can type `nsmake --help`. To get help on a particular mission (specific arguments, ...): `nsmake $mission --help`.

# External libraries

## Example

With

**./baz.cpp**
```c
#include <json/json.h>
int main() {
    Json::Value val( Json::objectValue );
    val[ "smurf" ] = 17;
}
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

> If `jsoncpp` was not installed, nsmake will first try to do it as root or admin. If refused, nsmake will then install it locally (of course with the needed dependencies). Remark: global option `--no-root` allows to automatically refuse root/admin installations.

## Where is the information ?

During parsing, nsmake looks if requirements are repertoried in `[$nsmake_install_dir,$cwd/nsmake]/rules/cpp/*.yaml`. Content of these files are like:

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

Remark: `load_sets` is used only if nsmake does not find the include if the filesystem. On the contrary, `flag_sets` is used in all the case (notably to find the include, if there are some `include_paths` in it).

This is the preferred way of dealing with libraries: it allows decluttering of the sources, automatic download, and something between fast and zero configuration for the libraries.

These rules (the `.yaml` files) are maintained by the community. **Contributions are very welcome**. Please do not hesitate to send a pull request or a mail to add content !!

# Flags

Compilation and link flags can also be specified manually. They can be globally or locally or defined (for a sub-tree).

## Cmd line

For instance, `nsmake run -O3 xyz.cpp` will set optimization level at 3 by default. As shown by `nsmake --help`, some compilation and link flags are natively taken into account by nsmake. Specific flags can be passed directly using `--cpp-flag`/`--c-flag`/`--ld-flag`/... they are followed by *uri encoded* list of flags, separated by spaces. For instance `nsmake run --cpp-flag -fprofile-generate --ld-flag "--a-flag uri%20encoded%20stuff"` will send `-fprofile-generate` to the compiler and `["--a-flag", "uri encoded stuff"]` to the linker.

> Uri encoding can be obtained using the function `encodeURIComponent` under a `node` prompt (or inside the console of a web browser).

## Sources

Flags can also be specified in sources, via comments beginning with `//// nsmake `. The preprocessor of nsmake is fully conformant (does the same work than gcc or clang preprocessors), meaning that you can use `#ifdef`, `#include MACRO`, `#if` (e.g. with defined POSIX/...) and so on... to get conditionnal configurations.

In the following example:

```cpp
#if defined __GNUC__
//// nsmake cpp_flag -Wextra
#endif
//// nsmake obj_name ../foo_impl.cpp
//// nsmake global inc_path ../my_lib
```

* gnu compilers will have a `-Wextra` flag (the `cpp_flag` line).
* `../foo_impl.cpp` will be compiled and linker to the target (the `obj_name` line). It could have been in any language supported by nsmake for compilation. In general, `obj_name` can be used when information in the source tree is not complete enough for nsmake (if there's no rule to find needed objects automatically).
* a new include path will be added (for all the subsequent compilations). `inc_path` act as the `-I` flag. In the non-global case (no `global` keyword), the include path is added only for the subtree starting from the current file.

Here is a list of current nsmake flags supported in C/C++/Cuda/... source code:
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

There are several ways to generate and include code with nsmake. By default, there is a rule for files named like `($prg $arg0 $arg1 ...)$ext`. Additionally, the nsmake preprocessor looks for `NSMAKE_CMD(...)` and `NSMAKE_RUN(...)` instruction in the sources, for "inline" substitutions.

> The rules presented here defined by default. It is of course possible to add new ways to generate code, notably using [nsmake plugins](Nsmake-plugins).

## Generated files

With

**./foo.cpp**
```c
#include "(my_date.js 'my_val').h"
#include <iostream>
int main() {
    std::cout << my_val << std::endl;
}
```

**./my_date.js**
```js
process.stdout.write( `const char *${ process.argv[ 2 ] } = "${ Date() }";` );
```

```bash
nsmake run foo.cpp
```

will generate `(my_date.js 'my_val').h` with the compilation date. The generator follows quasi-lisp syntax: first argument is an uri-encoding of the file to be compiled and executed (it can be in any language supported by nsmake). The following arguments are used for the execution. Simple or double quoted arguments are passed directly. Not quoted arguments are considered as uri-encoded "targets" (found using "generators" of nsmake, including of course the "identity" generator which simply looks in the filesystem of the client). It a target starts with a `#`, nsmake will take a look in `$nsmake_install_dir/rules/gen/` (feel free to explore this directory, and to make pull request to add features). It allows to correctly register the dependencies, and use recursively generated files.

Additionally, if the first argument is between quotes, nsmake will consider that it is the script content. In this case the second argument must the extension for the corresponding script.

Complex code generation procedure may lead to very long filenames. To handle this, it is possible to use "aliases", which can be considered as internal symbolic links. Example:

**./foo.cpp**
```cpp
//// nsmake alias zipped.h (char_repr.js 'fooz' ('bzip2 -c $@' '.sh' foo.cpp)).h
#include "zipped.h"
// -> fooz contains a representation of bzipped foo.txt
```

**./char_repr.js**
```javascript
const fs = require( "fs" );
process.stdout.write( `const unsigned char ${ process.argv[ 2 ] }[] = {${ fs.readFileSync( process.argv[ 3 ] ).toJSON().data }};` );
```

For more general information (syntax, recursive code generation, ...), there's a wiki entry for [information on `(...)` file generation](Generic-file-generation).

## Inline code generation (NSMAKE_CMD/NSMAKE_RUN)

It is also possible to include generated code without having to create separated files.

`NSMAKE_CMD( PROG, LANG, ... )` and `NSMAKE_RUN( SRC, ... )` allows for arbitrary compile time substitutions directly into the sources.

The parameters of `NSMAKE_CMD` are:
* the content of a program that will output the code in standard output
* an extension (`.cpp`, `.py`, `.js`, ...) to describe the program type. If not specified, nsmake assumes that it is in the same language than the surrogate source.
* optional arguments to be passed to the executable.

In this simple example:

```c
int a[] = NSMAKE_CMD( "process.stdout.write( `{${ [...Array( 10 ).keys()].map( x => x*x ) }}` )", ".js", 10 );
```

the code seen by the compiler will be

```c
int a[] = {0,1,4,9,16,25,36,49,64,81};
```

By the way, it can also be used in macros. For example, with:

```c
#define GOOGLE_COORDS( LOCATION ) NSMAKE_CMD( \
    "import json, sys, urllib.parse, urllib.request\n" \
    "url = 'http://maps.google.com/maps/api/geocode/json?address=' + urllib.parse.quote( '" LOCATION "' ) + '&sensor=false'\n" \
    "ans = json.loads( urllib.request.urlopen( url ).read().decode( 'UTF-8' ) )\n" \
    "crd = ans['results'][ 0 ]['geometry']['location']\n" \
    "print( '{ ' + str( crd['lng'] ) + ', ' + str( crd['lat'] ) + ' }' )\n", \
    ".py" \
)

double c[] = GOOGLE_COORDS( "Paris, France" );
double d[] = GOOGLE_COORDS( "Pouzioux" );
```

the compiler will see:

```c
double c[] = { 2.3522219, 48.856614 };
double d[] = { 0.273656, 46.607186 };
```

`NSMAKE_RUN( FILE, ... )` pursue the same goal than `NSMAKE_CMD` excepted that the file parameter must be a source file (actually a nsmake target), to be compiled and executed to produce the wanted output.

Example: with

**./hexa_corr.cpp**
```c
#include <iostream>
#include <vector>
int main( int argc, char ** argv ) {
    std::vector<int> v( 256, atoi( argv[ 1 ] ) );
    for( int i = 0; i < 10; ++i ) v[ '0' + i ] = i;
    for( int i = 0; i <  6; ++i ) v[ 'a' + i ] = 10 + i;
    for( int i = 0; i <  6; ++i ) v[ 'A' + i ] = 10 + i;
    std::cout << "{";
    for( int i = 0; i < v.size(); ++i )
        std::cout << v[ i ] << ",";
    std::cout << "}";
}
```

and a file containing

```c
int hexa_corr[] = NSMAKE_RUN( "hexa_corr.cpp", -1 );
```

the compiler will see

```c
int hexa_corr[] = {-1,-1...,-1,0,1,...}; // ascii -> numeric value
```

Of course, in all the cases (`NSMAKE_CMD` or `NSMAKE_RUN`), nsmake will run the scripts only if necessary, and takes care of the dependencies...

# Follow up

Here is some explanations about [how to test your code with gtest (google test) and nsmake](Testing-your-C---code-with-gtest-(google-test)).


