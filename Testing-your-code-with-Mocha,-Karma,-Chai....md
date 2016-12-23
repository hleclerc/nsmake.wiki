nsmake mocha [your options] your/**/entry_points.js

* compilation and testing in one command
* support for glob pattern
* compilation of the needed files only (interesting notably for big changes)
* support for nodejs and browsers (via the testa*ular [karma-runner](https://karma-runner.github.io/1.0/index.html). For instance `nsmake mocha --target-testing-env Chrome,Firefox,Nodejs my_tests/*.jsx` will tests the `my_tests/*.jsx` respectively on Chrome, Firefox, and Nodejs.
* automatic installation of modules if needed

## options
* `--mocha`: path to the mocha executable (if not specified, uses a local installation)
* `--mocha-reporter`: name of the mocha reporter
* `--target-testing-env`: list of testing environments. Can include NodeJS, or [target supported by karma launcher](https://karma-runner.github.io/latest/config/browsers.html) (e.g. Chrome, Firefox, PhantomJS, ...)

## Notes

If someone needs more advanced configuration, please tell us :)