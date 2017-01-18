# Some tutorials

* [Compilation of a C++ application](https://github.com/hleclerc/nsmake/wiki/Tutorial:-compilation-of-a-CPP-executable)
* [Packing/minification of a generic web application](https://github.com/hleclerc/nsmake/wiki/Tutorial:-compilation-of-a-generic-web-application)
* [Plugins](https://github.com/hleclerc/nsmake/wiki/Plugins)

# More specific information

* [Wiki home](https://github.com/hleclerc/nsmake/wiki/Home)
* [Testing a web/nodejs application using Mocha, Chai and Karma](https://github.com/hleclerc/nsmake/wiki/Testing-your-code-with-Mocha,-Karma,-Chai...)
* [Testing a C++ application using gtest](https://github.com/hleclerc/nsmake/wiki/Testing-your-C---code-with-gtest-(google-test))
* [Description of libraries and prerequisites for your projects](https://github.com/hleclerc/nsmake/wiki/Flags-and-automatic-installation-of-libraries-for-compiler-languages)
* [Filters for code generation](https://github.com/hleclerc/nsmake/wiki/Flags-and-automatic-installation-of-libraries-for-compiler-languages.md)

# Implementations and limitations, by language

Full support:
* C/C++: OK
* Javascript, Typescript, Coffeescript: OK

Partial support
* Python: simple execution. No tracking of dependencies, no libraries and prerequisites handling (user have to download stuff by themselves). No python version handling.
* Sh: simple execution. No tracking of dependencies, no libraries and prerequisites handling (user have to download stuff by themselves).

To be implemented
* Cuda/Asm/...
* Other shells: Powershell, Zsh, ...

Please do not hesitate to send a request, a comment or a contribution for any language or improvement.

# TODO

* Execution on distant machines
* Further speed optimizations
