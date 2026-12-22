The recent history is in the project's [README](https://github.com/uhop/node-re2/blob/master/README.md). This is the most complete history:

| Version | Notes |
|---------|-------|
|1.27.3|Security fix **GHSA-q869-jw9f-fxrg** (reported by [Rui Wang](https://github.com/rui-wang-8)): `replace()` read freed memory when its replacer function used the same `RE2` object on another string, and an earlier call had already used the subject. The result could hold bytes of other strings, or the process could crash. The native part of `replace()` now keeps its own hold on the subject for the whole call. **Input changed during a call** (reported by [Rui Wang](https://github.com/rui-wang-8), [Aditay Kumar (Aditya Sunny)](https://github.com/adityasunny06help-coder), [ConnorDev1337](https://github.com/ConnorDev1337), and [Kuniyoshi Noguchi](https://github.com/KuniNogu) with Taihei Shimamine): the process no longer crashes when a program detaches or resizes a binary subject from a replacer, or a binary pattern from a warning handler. Results of `exec()`, `match()`, `split()`, and `RE2.Set` no longer run setters defined on `Array.prototype`. **`replace()` follows `RegExp` more closely**: it converts the subject first and then the replacement, and a replacer receives the converted string as its input argument. A replacer's result keeps its NUL characters, where it was cut at the first one (found by [Lucian Mocanu](https://github.com/alumni) in [#300](https://github.com/uhop/node-re2/pull/300)). An exception thrown by a `useBuffers` getter reaches the caller, where it ended the process. **Memory of dropped objects** (reported by [Mitchy25](https://github.com/Mitchy25), [#294](https://github.com/uhop/node-re2/issues/294)): an `RE2` object now tells V8 how much native memory its search cache can hold, so V8 collects dropped objects sooner. In a test that dropped 3,000 objects, the peak fell from 2.2 GB to 0.5 GB on Node 26. A program that creates an object for each long text can run slower. `RE2.Set` doesn't report its memory, so reuse sets; see [Good practices](Good-practices). Speed: a function replacer on a large binary subject is slower, since the subject is copied first (34% for 1 MB with one match), and `exec()` and `split()` are faster. Documentation: a wiki page on good practices, and a clearer scope in the security policy. Internal: RE2 2026-12-08, and updated dependencies.|
|1.27.2|Security fix **GHSA-8c7q-3287-wq7p** (reported by [AmirWilayah](https://github.com/AmirWilayah) (ADGepuk Research)): `replace()` with a function replacer took quadratic time on non-ASCII text. For every match, the position passed to the replacer was counted from the start of the subject. `replace()` now continues the count from the previous match, so its time grows linearly. **`match()` indices after a sticky start**: with the `d` and `y` flags and a non-zero `lastIndex`, `match()` counted `indices` from `lastIndex`. They now count from the start of the input, like `RegExp`. **Memory leak in embedders** ([#292](https://github.com/uhop/node-re2/pull/292), fixed by [YT](https://github.com/magurotuna)): the `RE2` and `RE2.Set` templates outlived their Node.js environment and kept its context in memory. An embedder that frees many environments in one isolate could run out of memory. A test runner that gives each test file its own environment is one such embedder. The templates are now released when their environment ends. Documentation: the README states the threat model and notes line-ending differences on Windows. The wiki documents the memory cost of Unicode classes and the differences from `RegExp` that come from RE2 syntax. Internal: a multi-environment test in CI, and updated dependencies.|
|1.27.1|Two denial-of-service security fixes (reported by [AmirWilayah](https://github.com/AmirWilayah) (ADGepuk Research)). **GHSA-7gf8-v4c4-pph7**: `split()` with a zero-width match ahead of its search position (`\b`, `\B`, or `^` and `$` with the `m` flag) took quadratic time and returned one piece per character. It now follows the ECMAScript `SplitMatcher` algorithm, which also corrects its output. **GHSA-x77q-8rq8-rq6v**: an incomplete fix for GHSA-8hcv-x26h-mcgp. A `replace()` template with `$'` or `` $` `` still built its whole result in native memory, so a small subject could abort the process or get it killed in a memory-limited container. `replace()` now sizes such a result first and throws a `RangeError` before allocating it. A result on binary input is capped at the larger of V8's maximum string length and twice the input size. **`\B` on character boundaries**: `\B` no longer matches between the bytes of one multi-byte character in `test()`, `search()`, `exec()`, `match()`, `matchAll()`, `replace()`, or `split()`. `RE2.Set` keeps this limit; see [Edge cases](Edge-cases). **`split()` limit**: it is now converted with `ToUint32` as ECMA-262 requires, so a limit of `0` returns no pieces where it used to mean no limit. Global `match()` on a `Buffer` ending in a truncated character keeps its final empty match. The `'warnOnce'` Unicode warning prints once under worker threads. Rarely met details moved from the README to the wiki. Updated dependencies.|
|1.27.0|**Binary input beyond `Buffer`** ([#233](https://github.com/uhop/node-re2/issues/233)): every method that took a `Buffer` now also accepts any `TypedArray` (for example, `Uint8Array`), `DataView`, `ArrayBuffer`, and `SharedArrayBuffer`, read as raw UTF-8 bytes at the view's offset and length. Patterns, flags, `replace()` replacement values, and `RE2.Set` patterns accept them too. Results are still `Buffer` objects, which are `Uint8Array` instances. The TypeScript definitions carry the wider input type. **Constructor crash fix** (reported and fixed by [theosotr](https://github.com/theosotr), [#285](https://github.com/uhop/node-re2/issues/285), [#286](https://github.com/uhop/node-re2/pull/286)): `new RE2(x)`, where `x` was a non-`RE2` native object such as an `RE2.Set` or a `MessagePort`, crashed the process; it now throws a `TypeError`, like any other unsupported argument. **`matchAll()` converts its argument to a string**, as `String.prototype.matchAll()` does, and an empty match advances past a whole code point, so it never splits a surrogate pair. Internal: Abseil 20260817.0, `nan` 2.29.0, `install-artifact-from-github` 1.8.1, `node-gyp` 13.0.2, a dead UTF-16 length helper removed, and a dependency refresh.|
|1.26.1|Security fix **GHSA-j4r3-hg7j-8chg** (reported by [Ovo](https://github.com/OvOhao), [#272](https://github.com/uhop/node-re2/issues/272)): **out-of-bounds read on truncated UTF-8 in `Buffer` input.** The native helper that measures a character's byte length derived it from the lead byte alone, with no bound on the remaining input. `Buffer` arguments reach the native layer verbatim &mdash; only strings are re-encoded into well-formed UTF-8 &mdash; so a `Buffer` ending in a truncated multi-byte lead promised continuation bytes that were not there, and the result builders read up to 3 bytes past the end. In `replace()` and `split()` those bytes were copied into the returned `Buffer`, disclosing adjacent heap memory to JavaScript; the same over-read occurred while translating or escaping a `Buffer` **pattern**, and in the **replacement** argument of `replace()`. Every read site now clamps the character size to the bytes that actually remain, so a truncated tail round-trips as the bytes it really holds. Affects `Buffer` input only &mdash; string input was never at risk, since re-encoding guarantees every multi-byte sequence is complete. Internal: dependency refresh (TypeScript 7, nan 2.28.0), and a benchmark covering the clamped paths.|
|1.26.0|**Verified prebuilt downloads.** The install script now checks every binary downloaded from GitHub against SHA-256 hashes pinned in the npm package (the `artifactHashes` field in `package.json`, stamped at publish time by [install-artifact-from-github](https://github.com/uhop/install-artifact-from-github) 1.7.0's `hash-github-cache`). Because the hashes ship in the immutable npm tarball, a release asset swapped after publish no longer matches &mdash; the download is rejected and the addon builds from source instead. Custom mirrors (`RE2_DOWNLOAD_MIRROR`) serve the deployer's own builds and are intentionally not checked. **Smaller Linux prebuilts.** Linux `.node` binaries are stripped of debug sections before compression; the compressed download shrinks ~13× (e.g. `linux-x64`: 6.1 MB → 0.5 MB). macOS and Windows binaries were already lean. **New `RE2_DOWNLOAD_FORCE_BUILD`** environment variable: set to a non-empty value to skip the prebuilt download entirely and always build from source. Internal: CI checks out only the vendor submodules, so an unpushed wiki pointer can no longer break builds; fleet-standards housekeeping.|
|1.25.2|Two denial-of-service security fixes (reported by [ataberk-xyz](https://github.com/ataberk-xyz)). **GHSA-6hxr-mr5r-9836**: a global `String.prototype.match` whose pattern can match the empty string (`a*`, `b?`, `(?:)`, &hellip;) advanced the cursor by the match length, so a zero-width match never moved it &mdash; the native loop collected the same empty match forever, growing memory without bound and blocking the event loop. Zero-width matches now advance one code point, mirroring `split` and the built-in engine (`'xxxx'.match(/a*/g)` returns five empty strings). **GHSA-ff84-5f28-78qj**: `lastIndex` was validated against the subject's UTF-8 byte length but walked as a UTF-16 code-unit count, so on a non-ASCII subject an out-of-range `lastIndex` passed validation and read past the buffer &mdash; crashing the process (`SIGSEGV`) or copying a few adjacent heap bytes into the result. `lastIndex` is now validated against the true UTF-16 length, and the buffer walk is bounded by the buffer size.|
|1.25.1|Security fix **GHSA-8hcv-x26h-mcgp** (reported by [ataberk-xyz](https://github.com/ataberk-xyz)): a global `replace()` using an output-amplifying replacement template (`$'` or `` $` ``) on very large input could exceed V8's maximum string length and abort the whole process from native code. It now throws a catchable `RangeError`, matching the built-in engine.|
|1.25.0|Added all Unicode 17.0.0 property classes including binary properties and Script_Extensions (#226). New `maxMem` option for `RE2.Set` to compile larger pattern sets that exceed the default 8 MiB DFA budget. Faster matching on pure-ASCII inputs via an offset fast path (~26× on deep matches). Narrowed supported Node.js to `^22.22.2 \|\| ^24.15.0 \|\| >=26.0.0` (drops Node 25.x and older patch ranges), mirroring `node-gyp` 13 which fixes a Node 26 build on Windows. Updated `node-gyp` to 13, Abseil to 20260526.0, and all dev dependencies. Documented npm 12's install-script approval requirement. Restructured LICENSE (#258).|
|1.24.1|Updated `nan` to 2.27.0 and migrated the remaining V8 14.6 APIs (`String::Utf8Length` / `WriteUtf8` → `*V2`, `Context::GetIsolate()` → `Isolate::GetCurrent()`) to add Node 26 to the supported runtime matrix.|
|1.24.0|Fixed multi-threaded crash in worker threads (#235). Added named import: `import {RE2} from 're2'`. Added CJS test. Updated docs and dependencies.|
|1.23.3|Updated Abseil and dev dependencies.|
|1.23.2|Updated dev dependencies.|
|1.23.1|Updated Abseil and dev dependencies.|
|1.23.0|Updated all dependencies, upgraded tooling. New feature: `RE2.Set` (thx, [Wes](https://github.com/wrmedford)).|
|1.22.3|Technical release: upgraded QEMU emulations to native ARM runners to speed up the build process.|
|1.22.2|Updated all dependencies and the list of pre-compiled targets: Node 20, 22, 24, 25 (thx, [Jiayu Liu](https://github.com/jimexist)).|
|1.22.1|Added support for translation of scripts as Unicode classes.|
|1.22.0|Added support for translation of Unicode classes (thx, [John Livingston](https://github.com/JohnXLivingston)). Added [attestations](https://github.com/uhop/node-re2/attestations).|
|1.21.5|Updated all dependencies and the list of pre-compiled targets. Fixed minor bugs. C++ style fix (thx, [Benjamin Brienen](https://github.com/BenjaminBrienen)). Added Windows 11 ARM build runner (thx, [Kagami Sascha Rosylight](https://github.com/saschanaz)).|
|1.21.4|Fixed a regression reported by [caroline-matsec](https://github.com/caroline-matsec), thx! Added pre-compilation targets for Alpine Linux on ARM. Updated deps.|
|1.21.3|Fixed an empty string regression reported by [Rhys Arkins](https://github.com/rarkins), thx! Updated deps.|
|1.21.2|Fixed another memory regression reported by [matthewvalentine](https://github.com/matthewvalentine), thx! Updated deps. Added more tests and benchmarks.|
|1.21.1|Fixed a memory regression reported by [matthewvalentine](https://github.com/matthewvalentine), thx! Updated deps.|
|1.21.0|Fixed the performance problem reported by [matthewvalentine](https://github.com/matthewvalentine) (thx!). The change improves performance for multiple use cases.|
|1.20.12|Updated deps. Maintenance chores. Fixes for buffer-related bugs: `exec()` index (reported by [matthewvalentine](https://github.com/matthewvalentine), thx) and `match()` index.|
|1.20.11|Updated deps. Added support for Node 22 (thx, [Elton Leong](https://github.com/eltonkl)).|
|1.20.10|Updated deps. Removed files the pack used for development (thx, [Haruaki OTAKE](https://github.com/aaharu)). Added arm64 Linux prebilds (thx, [Christopher M](https://github.com/cmanou)). Fixed non-`npm` `corepack` problem (thx, [Steven](https://github.com/styfle)).|
|1.20.9|Updated deps. Added more `absail-cpp` files that manifested itself on NixOS. Thx, [Laura Hausmann](https://github.com/zotanmew).|
|1.20.8|Updated deps: `install-artifact-from-github`. A default HTTPS agent is used for fetching precompiled artifacts avoiding unnecessary long wait times.|
|1.20.7|Added more `absail-cpp` files that manifested itself on ARM Alpine. Thx, [Laura Hausmann](https://github.com/zotanmew).|
|1.20.6|Updated deps, notably `node-gyp`.|
|1.20.5|Updated deps, added Node 21 and retired Node 16 as pre-compilation targets.|
|1.20.4|Updated deps. Fix: the 2nd argument of the constructor overrides flags. Thx, [gost-serb](https://github.com/gost-serb).|
|1.20.3|Fix: subsequent numbers are incorporated into group if they would form a legal group reference. Thx, [Oleksii Vasyliev](https://github.com/le0pard).|
|1.20.2|Fix: added a missing C++ file, which caused a bug on Alpine Linux. Thx, [rbitanga-manticore](https://github.com/rbitanga-manticore).|
|1.20.1|Fix: files included in the npm package to build the C++ code.|
|1.20.0|Updated RE2. New version uses `abseil-cpp` and required the adaptation work. Thx, [Stefano Rivera](https://github.com/stefanor).|
|1.19.2|Bugfix: infinite loop in matchAll() with empty matches. Thx, [ziyunfei](https://github.com/ziyunfei).|
|1.19.1|Bugfix: indices for the `d` flag when `lastIndex` is non zero. Bugfix: the match result. Thx, [teebu](https://github.com/teebu).|
|1.19.0|Added `hasIndices` AKA the `d` flag. Thx, [teebu](https://github.com/teebu).|
|1.18.3|Fixed bug with non-matched groups. Thx, [Dan Setterquist](https://github.com/dset).|
|1.18.2|Reference to the binary module by its full name.|
|1.18.1|Support for Node 16, 18, 20 + Darwin arm64 precompiled binaries.|
|1.18.0|Modified TS bindings, added a type test (thx, [Kenichi Kamiya](https://github.com/kachick) and [Jamie Magee](https://github.com/JamieMagee)).|
|1.17.8|Updated deps, added Node 19 as a pre-compilation target.|
|1.17.6|Implemented `dotAll`. Thx [Michael Kriese](https://github.com/viceice).|
|1.17.5|Updated deps, updated test/build targets, implemented `matchAll()` (thx, [ThePendulum](https://github.com/ThePendulum) and [David Sichau](https://github.com/DavidSichau)).|
|1.17.4|Updated deps.|
|1.17.3|Fixed bug with zero-length replacements.|
|1.17.2|Added support for the enhanced local mirroring by updating [install-artifact-from-github](https://github.com/uhop/install-artifact-from-github).|
|1.17.1|Fix for `lastIndex` for U+10000 - U+10FFFF UTF characters. Thx, [omg](https://github.com/omg).|
|1.17.0|Updated GYP, added support for Node 17, updated deps.|
|1.16.0|Updated the compiler (thx, [Sergei Dyshel](https://github.com/sergei-dyshel)), updated GYP, removed support for Node 10, added support for Node 16, updated TS bindings (thx, [BannerBomb](https://github.com/BannerBomb)).|
|1.15.9|Updated deps.|
|1.15.8|Updated deps.|
|1.15.7|Updated deps.|
|1.15.6|Technical release: less dependencies for the build.|
|1.15.5|Updated deps. Fixed a `node2nix`-related problem (thx [malte-v](https://github.com/malte-v)).|
|1.15.4|Updated deps. Fixed a yarn-related bug (thx [Michael Kriese](https://github.com/viceice)).|
|1.15.3|Extracted caching artifacts to separate packages. Added support for `RE2_DOWNLOAD_MIRROR` environment variable for precompiled artifact download during installation.|
|1.15.2|Added `linux-musl` target for precompiled images (thx [Uzlopak](https://github.com/Uzlopak)).|
|1.15.1|Refreshed dependencies, updated the verification check on installation, general maintenance.|
|1.15.0|Fix for multiline expressions (thx [Frederic Rudman](https://github.com/frudman)), `toString()` uses `source` now, updated deps.|
|1.14.0|New delivery mechanism for binary artifacts (thx [Brandon Kobel](https://github.com/kobelb) for the idea and the research) + minor fix to eliminate warnings on Windows.|
|1.13.1|Fix for Windows builds.|
|1.13.0|Got rid of a single static variable to support multithreading.|
|1.12.1|Updated re2 to the latest version.|
|1.12.0|Updated the way `RE2` objects are constructed.|
|1.11.0|Updated the way to initialize the extension (thx [BannerBomb](https://github.com/BannerBomb)).|
|1.10.5|Bugfix for optional groups (thx [Josh Yudaken](https://github.com/qix)), the latest version of re2.|
|1.10.4|Technical release: even better TypeScript types (thx [Louis Brann](https://github.com/louis-brann)).|
|1.10.3|Technical release: missing reference to TS types (thx [Jamie Magee](https://github.com/JamieMagee)).|
|1.10.2|Technical release: added TypeScript types (thx [Jamie Magee](https://github.com/JamieMagee)).|
|1.10.1|Updated re2 to the latest version (thx [Jamie Magee](https://github.com/JamieMagee)), dropped Node 6.|
|1.10.0|Added back support for Node 6 and Node 8. Now Node 6-12 is supported.|
|1.9.0|Refreshed dependencies to support Node 12. Only versions 10-12 are supported now (`v8` restrictions). For older versions use `node-re2@1.8`.|
|1.8.4|Refreshed dependencies, removed `unistd.h` to compile on Windows.|
|1.8.3|Refreshed dependencies, removed suppression of some warnings.|
|1.8.2|Bugfix to support the null prototype for groups. Thx [Exter-N](https://github.com/Exter-N).|
|1.8.1|Bugfix for better source escaping.|
|1.8.0|Clarified Unicode support, added `unicode` flag, added named groups &mdash; thx [Exter-N](https://github.com/Exter-N)! Bugfixes &mdash; thx [Barak Amar](https://github.com/nopcoder).|
|1.7.0|Implemented `sticky` and `flags` + bug fixes + more tests. Thx [Exter-N](https://github.com/Exter-N).|
|1.6.2|Bugfix for a prototype access. Thx [Exter-N](https://github.com/Exter-N).|
|1.6.1|Returned support for node 4 LTS. Thx [Kannan Goundan](https://github.com/cakoose).|
|1.6.0|Added well-known symbol-based methods of ES6. Refreshed NAN.|
|1.5.0|Bugfixes, error checks, better docs. Thx [Jamie Davis](https://github.com/davisjam), and [omg](https://github.com/omg).|
|1.4.1|Minor corrections in README.|
|1.4.0|Use re2 as a git submodule. Thx [Ben James](https://github.com/benhjames).|
|1.3.3|Refreshed dependencies.|
|1.3.2|Updated references in README (re2 was moved to github).|
|1.3.1|Refreshed dependencies, new Travis-CI config.|
|1.3.0|Upgraded NAN to 1.6.3, now we support node.js 0.10.36, 0.12.0, and io.js 1.3.0. Thx [Reid Burke](https://github.com/reid)!|
|1.2.0|Documented getUtfXLength() functions. Added support for `\c` and `\u` commands.|
|1.1.1|Minor corrections in README.|
|1.1.0|Buffer-based API is public. Unicode is fully supported.|
|1.0.0|Implemented all `RegExp` methods, and all relevant `String` methods.|
|0.9.0|The initial public release.|