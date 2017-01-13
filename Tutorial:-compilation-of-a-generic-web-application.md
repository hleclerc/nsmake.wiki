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
    - [Inline generated code (NSMAKE_RUN, NSMAKE_CMD)](#inline-generated-code-nsmake_run-nsmake_cmd)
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

TODO.....

## Inline generated code (NSMAKE_RUN, NSMAKE_CMD)

TODO.....

## Preprocessing directives

TODO.....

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
