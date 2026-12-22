# Good practices

`RE2` works in place of `RegExp` without special care. This page lists the habits that keep its memory use and running time low, and the situations worth avoiding.

## Create a regular expression once

Create an `RE2` or `RE2.Set` object once, outside the function that uses it, and reuse it:

```js
const RE2 = require('re2');

const word = new RE2('\\w+', 'u');

const hasWord = text => word.test(text);
```

Each object keeps its compiled pattern in native memory, together with a cache that grows while the object scans text. An object that you drop keeps that memory until V8 collects it. A program that creates an object for every call compiles the pattern every time, and the dropped objects can hold hundreds of megabytes before they are collected.

Reuse matters most for `RE2.Set`. A set holds many patterns, and V8 doesn't know how much native memory it takes, so V8 has no reason to collect dropped sets sooner.

## Limit a cache of patterns

When the patterns are known only at run time, such as patterns read from a configuration, keep the objects in a cache with a limit:

```js
const RE2 = require('re2');

const MAX_PATTERNS = 100;
const cache = new Map();

const getPattern = source => {
  let re = cache.get(source);
  if (!re) {
    if (cache.size >= MAX_PATTERNS) {
      cache.delete(cache.keys().next().value); // the oldest one
    }
    re = new RE2(source, 'u');
    cache.set(source, re);
  }
  return re;
};
```

An object with the `g` or `y` flag keeps its position in `lastIndex`, as in `RegExp`. Before you share such an object, set `lastIndex` to `0`.

If your users supply the patterns, limit the size of each pattern too. For more information, see [Memory cost of Unicode classes](Unicode-support#memory-cost-of-unicode-classes).

## Test many patterns with one set

To find out which of many patterns match a text, use one `RE2.Set` instead of a loop over `RE2` objects. A set scans the text once for all its patterns:

```js
const RE2 = require('re2');

const errors = new RE2.Set(['timeout', 'refused', 'not found'], 'iu');

errors.match('Connection refused'); // [1]
```

A set reports the numbers of the patterns that matched. To get the position or the groups of a match, run the `RE2` object for that pattern. For the full API, see [`RE2.Set`](https://github.com/uhop/node-re2#re2set) in the README.

## Use `test()` for a yes or no answer

To check whether a text matches, call `test()`. `exec()` and `match()` also build an array of results, which takes longer than the search itself on a short text.

## Keep `\B` apart from a long search

A pattern that joins `\B` with an alternative that searches far ahead, such as `a.*z|\B`, can take quadratic time in `test()` on non-ASCII text. Split the pattern in two:

```js
const RE2 = require('re2');

const range = new RE2('a.*z', 'u');
const inside = new RE2('\\B', 'u');

const matches = text => range.test(text) || inside.test(text);
```
