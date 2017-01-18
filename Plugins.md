Plugins allows you to add rules for file transformations. Pull requests are encouraged to let nsmake be "battery included" as much as possible. Nevertheless, if you feel that you need some more specific rules, or rules to override some in the main sources, you can define or use plugins.

You can declare the need for a plugin with:
* a line like `//// nsmake plugin https://github.com/shmurz/my_plugin.git` (`/*** ... */` or `#### ... ##` or ..., depedending on the language) in the source files,
* `--plugin https://github.com/shmurz/my_plugin.git` in the command line,
* a directory in `$where_i_launch_nsmake_client/nsmake/plugins`.

A plugin repository must contain a `main.js` file to describe the new rules (how to make a target, how to fullfill a mission, ...). It can refer to internal microservices as explained in the following tutorial

# Tutorial: compilation of LaTeX files

TODO (a better idea for a tutorial ?).