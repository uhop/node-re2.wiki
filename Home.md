# node-re2

[![Node.js CI][node-ci-img]][node-ci-url]
[![NPM version][npm-img]][npm-url]

[node-ci-img]:  https://github.com/uhop/node-re2/actions/workflows/tests.yml/badge.svg
[node-ci-url]:  https://github.com/uhop/node-re2/actions/workflows/tests.yml
[npm-img]:      https://img.shields.io/npm/v/re2.svg
[npm-url]:      https://npmjs.org/package/re2

# Search

&#128269; **[Search this wiki](https://uhop.github.io/wiki-search/app/?wiki=uhop/node-re2)** &mdash; ranked, deep-linked search via [wiki-search](https://github.com/uhop/wiki-search); [install the bookmarklet](https://uhop.github.io/wiki-search/) to search in place. Fallback: [GitHub wiki search](https://github.com/search?q=repo%3Auhop%2Fnode-re2&type=wikis).

# Documentation

**Installing**

- [Precompiled versions](Precompiled-versions) &mdash; how the prebuilt binary is downloaded at install time, and the source-build fallback.
- [Using with pnpm](Using-with-pnpm) &mdash; install notes specific to pnpm.
- [Using with yarn](Using-with-yarn) &mdash; install notes specific to Yarn.

**Using**

- [Good practices](Good-practices) &mdash; how to keep memory use and running time low, and what to avoid.
- [Unicode support](Unicode-support) &mdash; the Unicode warning level, the accepted `\p{...}` classes, their memory cost, and matching speed.
- [Helpers](Helpers) &mdash; length conversion helpers and the `internalSource` property.
- [Edge cases](Edge-cases) &mdash; limits and differences from the built-in `RegExp` that you rarely meet.

**Troubleshooting**

- [Problem: ABI mismatch in Electron](Problem-ABI-mismatch-in-Electron) &mdash; rebuilding the addon against Electron's bundled Node ABI.
- [Problem: different build and prod environments](Problem-different-build-and-prod-environments) &mdash; when the machine that builds is not the machine that runs.
- [Problem: installing in a non-ASCII directory](Problem-installing-in-a-directory-with-a-non-ASCII-name) &mdash; path-encoding pitfalls during the native build.

**Developers**

- [Working on this project](Working-on-this-project) &mdash; clone with submodules, build, and run the test suite.

**Research and notes**

- [Notes on building alternatives](Notes-on-building-alternatives) &mdash; why WASM and other build approaches were tried and parked.
- [Related projects](Related-projects) &mdash; the wider RE2 / regex-engine landscape.
- [FilteredRE2 evaluation](FilteredRE2-evaluation) &mdash; assessment of the prefilter-based multi-pattern API.
- [RE2 lookbehinds fork assessment](RE2-lookbehinds-fork-assessment) &mdash; the EPFL non-backtracking-lookbehind fork, and why it is not vendored.
- [V8 Fast API assessment](V8-Fast-API-assessment) &mdash; why V8's Fast API does not fit (and stays closed under N-API).
- [V8 non-backtracking RegExp engine](V8-non-backtracking-RegExp-engine) &mdash; V8's experimental linear engine versus RE2.

**Project**

- [Release history](Release-history) &mdash; the full release history with dates.

# About

This project provides Node.js bindings for [RE2](https://github.com/google/re2):
a fast, safe alternative to backtracking regular expression engines written by [Russ Cox](http://swtch.com/~rsc/).
To learn more about RE2, start with [Regular Expression Matching in the Wild](http://swtch.com/~rsc/regexp/regexp3.html). More resources are on his [Implementing Regular Expressions](http://swtch.com/~rsc/regexp/) page.

`RE2`'s regular expression language is almost a superset of what `RegExp` provides
(see [Syntax](https://github.com/google/re2/wiki/Syntax)), but it lacks backreferences and lookahead assertions. See the [README](https://github.com/uhop/node-re2/blob/master/README.md) for details.

`RE2` emulates standard `RegExp`, making it a practical drop-in replacement in most cases.
The constructor accepts `RegExp` directly, honoring all properties.

It works with binary data directly — [Node.js Buffers](https://nodejs.org/api/buffer.html), typed arrays, `DataView`, `ArrayBuffer`, `SharedArrayBuffer` — reducing overhead and making processing of long files fast.
