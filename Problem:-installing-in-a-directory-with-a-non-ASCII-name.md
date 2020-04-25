As reported in [#60](https://github.com/uhop/node-re2/issues/60) non-ASCII directory name can cause problems with `node-gyp`.

It is a limitation of `node-gyp` common for all Node extensions that use it (almost all of them). Just rename a directory.