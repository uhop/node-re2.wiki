# Dashboard

[![Node.js CI][node-ci-img]][node-ci-url]
[![NPM version][npm-img]][npm-url]

[![Known Vulnerabilities][snyk-img]][snyk-url]
[![Dependencies][deps-img]][deps-url]
[![devDependencies][dev-deps-img]][dev-deps-url]

[npm-img]:      https://img.shields.io/npm/v/re2.svg
[npm-url]:      https://npmjs.org/package/re2
[deps-img]:     https://img.shields.io/david/uhop/node-re2.svg
[deps-url]:     https://david-dm.org/uhop/node-re2
[dev-deps-img]: https://img.shields.io/david/dev/uhop/node-re2.svg
[dev-deps-url]: https://david-dm.org/uhop/node-re2?type=dev
[node-ci-img]:  https://github.com/uhop/node-re2/workflows/Node.js%20CI/badge.svg?branch=master
[node-ci-url]:  https://github.com/uhop/node-re2/actions?query=workflow%3A%22Node.js+CI%22
[snyk-img]:     https://snyk.io/test/github/uhop/node-re2/badge.svg?targetFile=package.json
[snyk-url]:     https://snyk.io/test/github/uhop/node-re2?targetFile=package.json

# About

This project provides bindings for [RE2](https://github.com/google/re2):
fast, safe alternative to backtracking regular expression engines written by [Russ Cox](http://swtch.com/~rsc/).
To learn more about RE2, start with an overview [Regular Expression Matching in the Wild](http://swtch.com/~rsc/regexp/regexp3.html). More resources can be found at his [Implementing Regular Expressions](http://swtch.com/~rsc/regexp/) page.

`RE2`'s regular expression language is almost a superset of what is provided by `RegExp`
(see [Syntax](https://github.com/google/re2/wiki/Syntax)), but it lacks two features: backreferences and lookahead assertions. See below for more details.

`RE2` object emulates standard `RegExp` making it a practical drop-in replacement in most cases.
`RE2` is extended to provide `String`-based regular expression methods as well. To help to convert
`RegExp` objects to `RE2` its constructor can take `RegExp` directly honoring all properties.

It can work with [node.js buffers](http://nodejs.org/api/buffer.html) directly reducing overhead
on recoding and copying characters, and making processing/parsing long files fast.

# Technical information

This project attempts to identify a user's platform and download a precompiled binary. Only if it fails, it will build a binary from scratch using local build tools.

See [Precompiled versions](./Precompiled-versions).

# Troubleshooting

* [Problem: installing in a directory with a non-ASCII name](./Problem:-installing-in-a-directory-with-a-non-ASCII-name)
* [Problem: Python 2.7 is required to build](./Problem:-Python-2.7-is-required-to-build)
* [Problem: unusual errors with yarn](./Problem:-unusual-errors-with-yarn)
* [Problem: ABI mismatch in Electron](./Problem:-ABI-mismatch-in-Electron)
* [Problem: different build and prod environments](./Problem:-different-build-and-prod-environments)

# Developers

See [Working on this project](./Working-on-this-project).
