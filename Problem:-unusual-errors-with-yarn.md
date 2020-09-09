At least one user reported problems using `re2` in a big project managed by [yarn](https://yarnpkg.com/) (see [#64](https://github.com/uhop/node-re2/issues/69)). It manifested itself as the following error:

```txt
Error: Cannot find module './build/Release/re2'
```

when removing an unrelated package. The same project builds fine with `npm`.

We were not able to debug it and suspect that it may be a `yarn` bug. Nevertheless, it would be nice to isolate it and fix it or file with the `yarn` project.

If you were lucky to isolate this problem in a reproducible manner, please open an issue ticket for that.