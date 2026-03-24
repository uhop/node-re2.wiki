[Electron](https://www.electronjs.org/) uses different Node environments for building and running applications ([#79](https://github.com/uhop/node-re2/issues/79)). This can cause ABI mismatches with native modules. See [Using Native Node Modules](https://www.electronjs.org/docs/tutorial/using-native-node-modules) for background.

To fix this, skip the precompiled download and build from source by setting `DEVELOPMENT_SKIP_GETTING_ASSET` to any non-empty value.

See [install-artifact-from-github](https://github.com/uhop/install-artifact-from-github/wiki) for more details.
