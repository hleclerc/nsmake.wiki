In this tutorial, we are going to create a javascript application for the web. We will see how to transpile, how to create create side targets, and so on...

# Table Of Contents

<!-- TOC -->

- [Table Of Contents](#table-of-contents)
- [Packing and creation of an html file](#packing-and-creation-of-an-html-file)
- [Libraries](#libraries)
- [Importing](#importing)
    - [External ressources](#external-ressources)
    - [Local modules](#local-modules)
    - [Conditionnal importation](#conditionnal-importation)
- [Preprocessor](#preprocessor)
    - [Generated files (filters)](#generated-files-filters)
    - [Inline code generation (NSMAKE_RUN, NSMAKE_CMD)](#inline-code-generation-nsmake_run-nsmake_cmd)
    - [Preprocessing directives](#preprocessing-directives)
- [Transpilation](#transpilation)
    - [Babel](#babel)
    - [Arbitrary transformations](#arbitrary-transformations)
- [Minification](#minification)
- [Hot Module Reload](#hot-module-reload)
- [Some css/sass/...](#some-csssass)
- [Complete list of inline nsmake commands](#complete-list-of-inline-nsmake-commands)

<!-- /TOC -->

# Packing and creation of an html file

Let us consider the following example:

** ./a.js **
```js
document.write( "test app" );
```

The command

```bash
nsmake html a.js
```

will create `dist/a.js` (concatenation of the js content) and `dist/a.html` (entry point) that can be tested in your browser.

> `dist` is the default distribution directory. It can be changed using the flag `--dist-dir`. It is also possible to specify the name of the ouput files using the `-o` flag, with paths separated by `,`, in any order. For instance `nsmake html -o ep.js,index.html a.js` will set the output names to `ep.js` and`index.html`.

> Alternatively, if you want only the js file, you can use the `concat` or `min` missions. Besides, if you want the js file to be minified with the `html` mission, you can use the `--min` flag.

> If the goal is to run the generated code with node, you can simply use the `run` mission (see `nsmake --help` for a full list of missions).

# Libraries

Let's take an example from [material-ui](https://github.com/callemall/material-ui):

** ./b.jsx **
```jsx
//// nsmake html_content <div id='app'/>
import React from 'react';
import ReactDOM from 'react-dom';
import MuiThemeProvider from 'material-ui/styles/MuiThemeProvider';
import MyAwesomeReactComponent from './MyAwesomeReactComponent';

const App = () => (
  <MuiThemeProvider>
    <MyAwesomeReactComponent />
  </MuiThemeProvider>
);

ReactDOM.render(
  <App />,
  document.getElementById('app')
);
```

** ./MyAwesomeReactComponent.jsx **
```js
import React from 'react';
import RaisedButton from 'material-ui/RaisedButton';

const MyAwesomeReactComponent = () => (
  <RaisedButton label="My button" />
);

export default MyAwesomeReactComponent;
```

These files can be compiled with:

```bash
nsmake html b.jsx
```

> If react or material-ui is not installed, nsmake does it automatically for you.

The line `//// nsmake html_content <div id='app'/>` was understood as "add `<div id='app'/>` in the body of the html file". It was added in a file generated from the default html template (which of course can be changed). See [complete list of inline nsmake commands](#complete-list-of-inline-nsmake-commands) for more details.

# Importing

## External ressources

Generally, nsmake tries to find requirements in local ressources, and tries to download them if not present. Alternatively, it is possible to enforce the use of predefined urls, notably for CDNs:
* either by using the command line (ex: `--ext-lib "react https://unpkg.com/react@15/dist/react.js React"`),
* or by using an inline comment (ex: `//// nsmake ext_lib react https://unpkg.com/react@15/dist/react.js React`, in the sources, before declaration of the requirement)

In all cases, the commands are expecting three argument:
* the name of the requirement,
* the url,
* the variable used for the global namespace in the downloaded file (usually documented in the CDN links).

Links are automatically added to the generated html files, content not beeing present anymore in the js target.

## Local modules

TODO.............

## Conditionnal importation

* Nsmake understands `if ( typeof $xyz $cmp "undefined" ) ... [else ...]` where `$xyz` can be `window`, `(window)`, `process`, `(process)` (with or without spaces), and `$cmp` can be `!==`, `!=`, `==` or `===`. Remark: generally `window` is preferable over `process` because some web libraries may also need `process` to be globally defined (whereas `window` does not have to be globally defined for node libraries).
* One can use the preprocessor (explained [below](#preprocessor)) with defines from the command line (`-D...`) or from nsmake (Ex: `NSMAKE_JS_ENV_IS_$env` where `$env` is either `browser` or `nodejs`). For instance

```
//// nsmake ifdef NSMAKE_JS_ENV_IS_browser
var smurf = require("smurf");
//// nsmake endif
```

# Preprocessor

## Generated files (filters)

When nsmake looks for a requirement, it looks in the filesystem, but before that, it looks if the files can be generated. It basically applies for generation from languages like typescript, coffeescript, etc... and for rules defined in plugins. Moreover there's a predefined rule for files named like `($prg $arg0 $arg1 ...)$ext`, where `$prg` is a program or the name of a program (in any language), `$arg.` are the arguments passed as `argv`, and `$ext` is the output file extension.

`$prg` and `$arg.` are Uri-encoded (can be obtained via `encodeURIComponent` in a node console). If arguments are quoted (single or double), they are passed directly as strings. If `$prg` is quoted, nsmake consider that it represents the content of the program. In this case, `$prg` must be followed by a string with the extension of the generated source file (e.g. `".js"`, `'.sh'`, ...).

If `$prg` and `$arg.` are not quoted, they are considered as nsmake targets (i.e. a file in the filesystem, or something nsmake can generate). Thus, we may have recursive code generation, with an arbitrary number, clear positionning and proper dependency tracking of the arguments. Moreover, a value starting with `#` refers to a file stored in `$nsmake_install_dir/rules/gen/` (feel free to explore the directory, and feel free to make pull requests to add stuff in it :) ). 

Besides, to simplify the generated filenames, one can use the `//// nsmake alias $src $dst` directive. It adds an kind of "internal symbolic link".

Let's take some examples:
* Creation of base64 encoded versions of image(s), with variants (and proper dependency tracking):

```javascript
//// nsmake alias foo.js (#img_to_js.js foo.png "--resizes=64,32,16" "--blurs=,10x10").js
const foo = require( './foo' );
document.write( `<img src='${ foo.resize_16__blur_10x10 }'/>` );
document.write( `<img src='${ foo.resize_32__blur_10x10 }'/>` );
document.write( `<img src='${ foo.resize_64__blur_10x10 }'/>` );
document.write( `<img src='${ foo.resize_16 }'/>` );
document.write( `<img src='${ foo.resize_32 }'/>` );
document.write( `<img src='${ foo.resize_64 }'/>` );
```

* Recursivity, with an inline script (here, a shell script, used by `#export.js` which "`module.exports`" the content)

```javascript
require( './(#export.js ("sed s/a/b/" ".sh" foo.dat))' );
```

* Use of webpack filters:

```javascript
require( './(#wp.js "json-loader" pouet.json)' );
```

> For now, the webpack interface is far to offer a complete API. If you have specific needs, let us know, to discuss about how to handle that.

* ...

For more general information, there's a wiki entry for [information on `(...)` file generation](Generic-file-generation).

## Inline code generation (NSMAKE_RUN, NSMAKE_CMD)

It is also possible to include generated code, without having to create separated files: `NSMAKE_CMD( PROG, LANG, ... )` and `NSMAKE_RUN( SRC, ... )` allows for arbitrary compile time substitutions directly into the sources.

The parameters of `NSMAKE_CMD` are:
* the content of a program that will output the code in standard output
* an extension (`.cpp`, `.py`, `.js`, ...) to describe the program type. If not specified, nsmake assumes that it is in the same language than the surrogate source.
* optional arguments to be passed to the executable.

`NSMAKE_RUN` works as `NSMAKE_CMD` excepted that the first argument must be the name of a script (not the script content). For `NSMAKE_RUN`, the script name is directly followed by the optionnal arguments (no need to specify the type, it is already defined by the extension in the script name).

Here are some examples:

* Get the compilation date inside a script, using a shell command:

```javascript
const comp_data = NSMAKE_CMD( `echo '"'$(date)'"'`, ".sh" );
```

* Use of a script to replace the name of a place by its coordinates (using google maps):

```
```

```c
int a[] = NSMAKE_RUN( "", "Paris" );
```

* Use of a define for arguments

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



## Preprocessing directives

Nsmake comes with a preprocessor, working via `//// nsmake` or `/*** nsmake ... */` commands:
* `define var` declares `var` for the nsmake preprocessor.
* `ifndef var` cuts the following content until the next `/... nsmake endif` if var is defined in the nsmake preprocessor.
* `ifdef var` cuts the following content until a `/... nsmake endif` if var is not defined in the nsmake preprocessor.
* `endif` ends an `ifndef` or `ifdef` block

Additionnaly, `-Dxyz` in the command line allows to add `xyz` in defined variables.

For instance, if we want to exclude code if not in debug mode (actived for instance via `-DDEBUG` in the command line):

```javascript
//// nsmake ifdef DEBUG
print_some_stuff();
//// nsmake endif
```

Nsmake predefine some variables. For instance `NSMAKE_JS_ENV_IS_browser` is defined if targetting browsers, `NSMAKE_JS_ENV_IS_nodejs` is defined if targetting nodejs, ...

# Transpilation

## Babel

TODO.....

## Arbitrary transformations

TODO.....

# Minification

# Hot Module Reload

TODO.....

# Some css/sass/...

TODO.....

# Complete list of inline nsmake commands

Here is a list of "`//// nsmake `" commands (to be added in the sources):
* `ext_lib require_name url namespace_in_url`: the content of the requirement `require_name` is provided by `url` under the name `namespace_in_url`.
* `need_hmr`: enforce the use of Hot Module Reload. Usefull notably when HMR is *needed* to run the file.
* `alias dst src`: create an internal symbolic link (`dst` file is provided by `src`). Usefull notably for code generation when filenames are long and win to be factored.
* `trans script_name.js`: add an arbitrary transform to the current file. The js file (which can come from )
* `html_content ...`: add `...` in the body of the generated html file.
* `html_template name.html`: template used for html generation. Substituted variables are:
  * `$HEAD_DECLARATIONS`: content that must be in the head of the html document (css links, ...),
  * `$HTML_CONTENT`: content of `//// nsmake html_content` line,
  * `$SCRIPTS`: links to all the needed scripts (generated files, external libs, ...).
* `define var`: declare `var` for the nsmake preprocessor.
* `ifndef var`: if var is defined in the nsmake preprocessor, cut the following content until the next `//// nsmake endif`.
* `ifdef var`: if var is not defined in the nsmake preprocessor, cut the following content until a `//// nsmake endif`.
* `endif`: end of `ifndef`, `ifdef`, ...



tests types for require (+ use of else)):

```js
if ( typeof window  !== "undefined" ) // or typeof( ... )
if ( typeof process !== "undefined" ) // or typeof( ... )
if ( typeof window  === "undefined" ) // or typeof( ... )
if ( typeof process === "undefined" ) // or typeof( ... )
if ( typeof window  !=  "undefined" ) // or typeof( ... )
if ( typeof process !=  "undefined" ) // or typeof( ... )
if ( typeof window  ==  "undefined" ) // or typeof( ... )
if ( typeof process ==  "undefined" ) // or typeof( ... )
```

var process={env:{NODE_ENV:{ process.env.NODE_ENV
"production"

nsmake es_version 5, 6
nsmake need_hmr
nsmake html_content
nsmake html_template

nsmake ht --es-target "targets:{browsers:['last 3 versions']}" ex/pouetox.js


//// nsmake ext_lib react     https://unpkg.com/react@15/dist/react.js         React
//// nsmake ext_lib react-dom https://unpkg.com/react-dom@15/dist/react-dom.js ReactDOM

Proxying react => not in production. Not trivial update => maybe not possible with RHU

Generation:
```js
"./filename!..%2Fgenerator.ts(./operations.ts,.ts)"
// Rec:
"./filename!..%2Fgenerator.ts(./another_name,.ts)"
```

When a module is needed, by default, it tries to download it using `npm install`

...
