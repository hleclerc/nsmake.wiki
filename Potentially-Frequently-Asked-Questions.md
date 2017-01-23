* I want to force a given version of a library
  * First, rules for libraries can be surdefined in the project (nsmake/rules/...), enabling notably to specify particular flags or commands.
  * When you want to encapsulate the information (for all the languages) or when rules do not apply (e.g. with `npm` in the javascript world), you can add `//// nsmake lib_version ...` commands inside the sources (before the `include`s, `require`s or other commands that look for dependencies). For instance, `//// nsmake lib_version lodash ^1.0.0` (the text after the name of the library is passed to the install command under the name `$LIB_VERSION`).

* How does nsmake compares to Scons/Fbuild/Cmake/Bazel...
  * nsmake is fast, (more) correct and overall, let you stop writing trivial or redundant information: flexibility in this case is not opposed to productivity.
  * nsmake (deeply) understand code generation (notably inline and by files).
  * nsmake compiles only the needed stuff. For instance, if you want to test a file, it may be a strong waste of time to compile and link the whole project...
  * nsmake is intended to work for any kind of language, which in general implies specific build tools

* How does nsmake compares to Grunt/Webpack/Brunch/...
  * nsmake dramatically reduces the need for global files (boilerplates, ...), to promote inference (data that can already be found in the source tree) and encapsulation.
  * nsmake is correct: incremental build and watch mode are secured.
  * nsmake takes care of prerequisites (installation of libraries, plugins, ...), to stop error prone (and boring) installation instruction, to handle version need evolution, ...
  * nsmake enables several ways to generate source code, for more flexibility and clarity.
  * nsmake is intended to work for any kind of language (not only for the javascript world).
  * nsmake takes care (from the ground) of html generation.


