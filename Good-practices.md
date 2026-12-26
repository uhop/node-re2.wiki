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

Reuse matters most for `RE2.Set`, since a set holds many patterns, and for patterns with a large Unicode class, such as `\p{L}`. In version 1.27.3 and earlier, V8 doesn't know how much native memory such an object takes, so it has no reason to collect dropped ones sooner.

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

On bytes, separate objects can be faster than a set in two cases: with few patterns, and with patterns that begin with a character that is rare in the text. RE2 can skip ahead to the first character of a single pattern. Time both on your own data.

## Search large text as bytes

RE2 searches UTF-8 bytes. When you pass a string, each `RE2` object converts it first, and on a large text the conversion can take longer than the search. Files and network responses arrive as bytes, so search the bytes, and make strings only from the matches that you need:

```js
const {readFile} = require('node:fs/promises');
const RE2 = require('re2');

const link = new RE2('href="([^"]*)"', 'g');

const getLinks = async path => {
  const page = await readFile(path); // bytes, since no encoding is given
  const offsets = link.offsets(page, {groups: 1});
  const links = [];
  // four numbers for each match: its start and end, then those of its group
  for (let i = 0; i < offsets.length; i += 4) {
    links.push(page.toString('utf8', offsets[i + 2], offsets[i + 3]));
  }
  return links;
};
```

_(Since the next release)_ The `offsets()` method, and `matchAll()` on bytes. In earlier versions, call `exec()` on the bytes in a loop. For the options of `offsets()`, see [`offsets()`](https://github.com/uhop/node-re2#offsets) in the README.

For a response from `fetch()`, get the bytes with `Buffer.from(await response.arrayBuffer())`. If you have a string and several patterns, convert it once with `Buffer.from(text)`, and pass the result to each pattern.

The following table shows the time on an HTML page of 1 MB, mostly ASCII, with Node.js 26 on Linux x64:

| Task              | String                    | Bytes                                      |
| ----------------- | ------------------------- | ------------------------------------------ |
| Test ten patterns | 7.9 ms                    | 2.5 ms, or 3.0 ms with one `Buffer.from()` |
| Collect all links | 11.5 ms with `matchAll()` | 1.9 ms with `offsets()`                    |

Before you search bytes, check two things:

- **The encoding is UTF-8.** RE2 doesn't report another encoding, and matches of non-ASCII text are missing or wrong. Convert such a text first, for example with `Buffer.from(new TextDecoder('windows-1251').decode(page))`.
- **Positions are in bytes.** Use them with the bytes that you searched. In a string of the same text, a position after the first non-ASCII character is different.

## Use `test()` for a yes or no answer

To check whether a text matches, call `test()`. `exec()` and `match()` also build an array of results, which takes longer than the search itself on a short text.

## Know what an object costs

An `RE2` object keeps its compiled pattern and a cache in native memory. The size depends on the pattern, and Unicode classes and counted repeats make it grow. The following table shows the memory that RE2 holds for one object after it has checked one short text:

| Pattern                                    | Memory    |
| ------------------------------------------ | --------- |
| `^[a-z]+$`, `(\w+)@(\w+)`                  | a few KiB |
| `^\p{L}+$`                                 | 0.1 MiB   |
| `^\p{L}{2,15}$`                            | 0.8 MiB   |
| `^\p{L}{2,100}$`                           | 0.9 MiB   |
| `^\p{L}{2,100}$` with a `maxMem` of 64 MiB | 5.2 MiB   |

The numbers come from Linux x64. The cache can grow as an object scans more text, up to the memory budget of the pattern, which is 8 MiB by default. An application with many patterns holds that memory for each of them, so count the objects as well as their size.

## Check the length of a text in JavaScript

A counted repeat of a large class, such as `\p{L}{3,30}`, is expensive: RE2 writes the class out once for each repetition. Past 15 repetitions of `\p{L}`, the pattern outgrows its memory budget, and RE2 matches with a much slower engine. The results stay the same.

To check a whole text, such as a name, leave the upper limit out of the pattern:

```js
const RE2 = require('re2');

const letters = new RE2('^\\p{L}{3,}$', 'u');

const isName = text => text.length <= 30 && letters.test(text);

isName('Александра'); // true
```

On a name of 20 letters, this check takes about a tenth of the time of `^\p{L}{3,30}$`. The `length` property counts a character outside the Basic Multilingual Plane, such as 😀, as two.

Small classes don't have this problem. For example, `[a-z]{3,30}` and `\w{3,30}` stay within the budget.

## Raise `maxMem` for a counted repeat of a large class

_(Since the next release)_ Earlier versions of `RE2` accept the `maxMem` option and ignore it.

To search a long text for a counted repeat of a large class, give the pattern a larger memory budget:

```js
const RE2 = require('re2');

const name = new RE2('\\p{L}{2,100}', 'gu', {maxMem: 64 * 1024 * 1024});

'Анна, Jean'.match(name); // ['Анна', 'Jean']
```

The value is in bytes, and the default is 8 MiB. The following table shows the largest number of repetitions that stays fast:

| Class             | 8 MiB | 16 MiB | 32 MiB | 64 MiB |
| ----------------- | ----- | ------ | ------ | ------ |
| `\p{Lu}`          | 25    | 50     | 100    | 201    |
| `\p{L}`           | 15    | 30     | 61     | 122    |
| `[\p{L}\p{N}_]`   | 13    | 27     | 54     | 109    |
| `\p{ID_Continue}` | 12    | 25     | 51     | 102    |

The numbers are for a pattern with nothing but the class and its count, such as `\p{L}{1,15}`. Everything else in the pattern takes its own share of the budget.

The gain is large on long texts. A search of 100,000 characters for `\p{L}{2,100}!` went from 65 ms to 0.19 ms on Linux x64 with Node.js 26. Three costs come with it:

- **Memory:** a pattern that keeps many possible matches open fills what it gets. For example, `a\p{L}{100}!` held 22 MiB after 1 MB of mixed text with the 64 MiB budget, and 0.9 MiB with the default.
- **The first search:** RE2 builds its cache as it reads. With a large program, the first few searches can take hundreds of milliseconds.
- **Every such object:** each one has a budget of its own. Copies made with `new RE2(re)` or by `matchAll()` share it, unless you change the `i`, `m`, or `s` flag.

Raise the budget for a pattern that searches a lot of text, and keep the default for the others.

## Keep `\B` apart from a long search

In version 1.27.3 and earlier, a pattern that joins `\B` with an alternative that searches far ahead, such as `a.*z|\B`, can take quadratic time on non-ASCII text. With such a version, split the pattern in two:

```js
const RE2 = require('re2');

const range = new RE2('a.*z', 'u');
const inside = new RE2('\\B', 'u');

const matches = text => range.test(text) || inside.test(text);
```
