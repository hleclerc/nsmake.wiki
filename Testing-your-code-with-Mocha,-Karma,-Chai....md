nsmake mocha [your options] your/**/entry_points.js

* compilation and testing in one command
* support for glob pattern
* compilation of the needed files only (interesting notably for big changes)
* support for nodejs and browsers (via the testa*ular [karma-runner](https://karma-runner.github.io/1.0/index.html). For instance `nsmake mocha --target-testing-env Chrome,Firefox,Nodejs my_tests/*.jsx` will tests the `my_tests/*.jsx` respectively on Chrome, Firefox, and Nodejs.
* automatic installation of modules if needed

## options
* `--mocha`: path to the mocha executable (if not specified, uses a local installation)
* `--mocha-reporter`: name of the mocha reporter
* `--target-testing-env`: list of testing environments. Can include NodeJS, or [target supported by karma launcher](https://karma-runner.github.io/latest/config/browsers.html) (e.g. Chrome, Firefox, ChromeCanary, PhantomJS, Opera, IE, Safari, ...)

## Example

With the file `foo.js` containing

```js
//// nsmake ext_lib chai http://chaijs.com/chai.js chai
import { assert } from "chai"

describe( 'A', function() {
    it( 'Test specific stuff', function() {
        assert.equal( 'foo', "foo" );
        assert.notEqual( 'foo', "bar" );
    } );
});
```

the command

`nsmake mocha --target-testing-env Firefox,Chrome,Nodejs ex.js`

Should give something like

```
npm install ... for non-installed stuff
...
  A
    ✓ Test specific stuff (4007ms)

  1 passing

START:
24 12 2016 00:31:28.347:INFO [launcher]: Starting browser Firefox
24 12 2016 00:31:28.357:INFO [launcher]: Starting browser Chrome
  A
    ✔ Test specific stuff
```

The line `//// nsmake ext_lib chai http://chaijs.com/chai.js chai` is here because the chai node_module is meant to be used only for nodejs. The browser version has to be downloaded as a separate script.

## Notes

If someone needs more advanced configuration, please tell us :)
