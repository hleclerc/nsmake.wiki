In this tutorial, we are going to create a javascript application for the web. We will see how to transpile, how to create create side targets, and so on...

# Table Of Contents

<!-- TOC -->

- [Table Of Contents](#table-of-contents)
- [Packing and creation of an html file](#packing-and-creation-of-an-html-file)
- [Libraries](#libraries)

<!-- /TOC -->

# Packing and creation of an html file

Let us consider the following example:

```js
// cat << '// EOF' > a.js
document.write( "test app" );
// EOF
```

The command

```bash
nsmake html a.js
```

will create `dist/a.js` (concatenation of the js content) and `dist/a.html` (entry point) that can be tested in your browser.

> `dist` is the default distribution directory. It can be changed using the flag `--dist-dir`. It is also possible to specify the name of the ouput files using the `-o` flag, with paths separated by `,`, in any order. For instance `nsmake html -o ep.js,index.html a.js` will set the output names to `ep.js` and`index.html`.

# Libraries

Let's take an example from [material-ui](https://github.com/callemall/material-ui):

```jsx
// cat << '// EOF' > b.jsx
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
// EOF
```

```js
// cat << '// EOF' > MyAwesomeReactComponent.jsx
import React from 'react';
import RaisedButton from 'material-ui/RaisedButton';

const MyAwesomeReactComponent = () => (
  <RaisedButton label="My button" />
);

export default MyAwesomeReactComponent;
// EOF
```

It can be compiler (without any additionnal configuration) with:

```bash
nsmake html b.jsx
```

> If react or material-ui was not installed, nsmake will do it automatically for you. Alternatively, you can enforce the use of a CDN, either using the command line (the `--ext-lib` flag), or using an inline comment (for instance, `//// nsmake ext_lib react https://unpkg.com/react@15/dist/react.js React`)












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
