# Dashboard

[![Node.js CI][node-ci-img]][node-ci-url]
[![NPM version][npm-img]][npm-url]

[node-ci-img]:  https://github.com/uhop/node-re2/actions/workflows/tests.yml/badge.svg
[node-ci-url]:  https://github.com/uhop/node-re2/actions/workflows/tests.yml
[npm-img]:      https://img.shields.io/npm/v/re2.svg
[npm-url]:      https://npmjs.org/package/re2

[Release history](./Release-history)

# About

This project provides Node.js bindings for [RE2](https://github.com/google/re2):
a fast, safe alternative to backtracking regular expression engines written by [Russ Cox](http://swtch.com/~rsc/).
To learn more about RE2, start with [Regular Expression Matching in the Wild](http://swtch.com/~rsc/regexp/regexp3.html). More resources are on his [Implementing Regular Expressions](http://swtch.com/~rsc/regexp/) page.

`RE2`'s regular expression language is almost a superset of what `RegExp` provides
(see [Syntax](https://github.com/google/re2/wiki/Syntax)), but it lacks backreferences and lookahead assertions. See the [README](https://github.com/uhop/node-re2/blob/master/README.md) for details.

`RE2` emulates standard `RegExp`, making it a practical drop-in replacement in most cases.
The constructor accepts `RegExp` directly, honoring all properties.

It works with [Node.js Buffers](https://nodejs.org/api/buffer.html) directly, reducing overhead and making processing of long files fast.

# Technical information

At install time, the project downloads a precompiled binary for your platform. It builds from source only if the download fails.

See [Precompiled versions](./Precompiled-versions).

# Troubleshooting

See pages on the right marked with `Problem:`.

# Developers

See [Working on this project](./Working-on-this-project).
