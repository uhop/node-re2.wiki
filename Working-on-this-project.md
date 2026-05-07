This project uses git submodules, so the correct way to get it is:

```bash
git clone --recursive https://github.com/uhop/node-re2.git
cd node-re2
```

For older versions of `git`:

```bash
git clone https://github.com/uhop/node-re2.git
cd node-re2
git submodule update --init --recursive
```

Make sure you have the necessary [node-gyp dependencies](https://github.com/nodejs/node-gyp#installation) for your platform, then run:

```bash
npm install
```

By default `npm install` downloads a prebuilt binary matching the version in `package.json`. To force a local build, either change the version to something like `2.0.0-pre`, or create a `.development` file in the project root (it is gitignored).

`.gitignore` also lists `.developmentx` and `.xdevelopment` as convenient rename targets for `.development` when you want to toggle between local builds and prebuilt downloads.

## Build commands

When working on the C++ source under `lib/`, these are the day-to-day commands:

- **`npm run build`** — incremental build: compiles only the C++ files that changed since the last build. Use this while iterating on individual `lib/*.cc` files.
- **`npm run rebuild`** — full rebuild: cleans intermediate object files and recompiles everything from source. Use this after pulling new submodule revisions, after editing `binding.gyp`, or when an incremental build produces unexpected results.
- **`npm run clean`** — removes the build output directory entirely (`build/`) and re-runs `node-gyp configure`. **Run this whenever you switch between Node versions** — the compiled `.node` artifact is keyed to a specific Node ABI, and `build`/`rebuild` will happily reuse cross-contaminated object files from the previous Node version, producing a binary that loads but crashes at runtime. `clean` is also the right move when the build directory is in a wedged state, or before switching between Release and Debug builds.

Debug variants (`build:dev`, `rebuild:dev`) compile with `--debug` and produce `build/Debug/re2.node` instead of `build/Release/re2.node`. Single-job variants (`build1`, `rebuild1`) drop the `-j max` parallel-compile flag — useful for getting cleaner error output when a build fails.

After a successful build, run the smoke test:

```bash
npm run verify-build
```

Then the full test suite:

```bash
npm test
```

## Updating a vendored dependency

To update a vendored dependency (e.g., [google/re2](https://github.com/google/re2)):

```bash
cd vendor/re2
git checkout TAG # e.g., git checkout 2022-06-01
```
