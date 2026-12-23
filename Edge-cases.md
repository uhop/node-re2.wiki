# Edge cases

`RE2` follows the built-in `RegExp` in ordinary use. This page lists limits and differences you rarely meet. For the common ones, such as the missing backreferences and lookahead assertions, see [Limitations](https://github.com/uhop/node-re2#limitations-things-re2-does-not-support) in the README.

## Result size of `replace()`

`replace()` throws a `RangeError` when its result is too long:

- A string result can't exceed V8's maximum string length, counted in UTF-8 bytes.
- A binary result can't exceed the larger of that length and twice the size of the input.

The check runs before the result is allocated, so a template that amplifies its input fails quickly:

```js
const RE2 = require('re2');

try {
  'a'.repeat(40000).replace(new RE2('a', 'g'), "$'");
} catch (error) {
  console.log(error instanceof RangeError); // true
}
```

The built-in engine counts UTF-16 code units, so multi-byte text reaches this limit sooner in `RE2`. For example, `'é'.repeat(31000).replace(pattern, "$'")` makes a string of about 480 million code units. The built-in engine returns it, and `RE2` throws because the result takes about 961 million bytes as UTF-8.

## `\B` in `RE2.Set`

A set search reports which patterns matched but not where. In the default `'unanchored'` mode, a `\B` in a pattern can match between the bytes of a multi-byte character:

```js
const RE2 = require('re2');

new RE2.Set(['\\B']).test('b中c'); // true
new RE2('\\B').test('b中c'); // false
/\B/u.test('b中c'); // false
```

To test such a pattern, use an individual `RE2` object.

## `lastIndex` inside a surrogate pair

A character such as 😀 takes two positions in a string, a surrogate pair. When `lastIndex` points to the second one, `RE2` starts from the next character. The built-in `RegExp` with the `u` flag steps back to the start of the pair, as ECMA-262 requires:

```js
const RE2 = require('re2');

const re2 = new RE2('.', 'g');
re2.lastIndex = 1;
re2.exec('😀a'); // 'a' at 2

const re = /./gu;
re.lastIndex = 1;
re.exec('😀a'); // '😀' at 0
```

Code that increments `lastIndex` after an empty match meets this case. With the step forward, its loop ends. With `RegExp` and the `u` flag, it finds the same empty match again and again.

## Differences that come from RE2 syntax

`RE2` passes `\s`, `\S`, `.`, `^`, `$`, `\b`, and `\B` to RE2 unchanged, so they keep the meaning RE2 gives them. RE2 defines its syntax in [`doc/syntax.txt`](https://github.com/google/re2/blob/main/doc/syntax.txt), which its wiki shows as the [Syntax](https://github.com/google/re2/wiki/Syntax) page. For some whitespace characters and line terminators, that meaning differs from the built-in `RegExp`. Text with Windows line endings (`\r\n`) meets the differences in `.` and in the line anchors.

`\d`, `\D`, `\w`, and `\W` match the same characters in both engines, with or without the `i` flag. So do `^` and `$` without the `m` flag.

### Whitespace: `\s` and `\S`

RE2 defines `\s` as `[\t\n\f\r ]`. The built-in `RegExp` matches 20 more code points: the vertical tab (U+000B), the line and paragraph separators (U+2028 and U+2029), the byte order mark (U+FEFF), and every Unicode space separator other than the space: U+00A0, U+1680, U+2000&ndash;U+200A, U+202F, U+205F, and U+3000. `\S`, `[\s]`, and `[^\s]` differ on the same code points.

```js
const RE2 = require('re2');

'a\u00a0b c'.split(/\s+/); // ['a', 'b', 'c']
'a\u00a0b c'.split(new RE2('\\s+')); // ['a\u00a0b', 'c']
```

To match the same characters as `RegExp`, write the class out. Use `[\t\n\v\f\r \u00a0\u1680\u2000-\u200a\u2028\u2029\u202f\u205f\u3000\ufeff]` for `\s`, and the same class with a leading `^` for `\S`.

### Any character: `.`

Without the `s` flag, RE2's `.` matches any character except `\n`. The built-in `RegExp` excludes every line terminator, so it doesn't match `\r`, U+2028, or U+2029 either:

```js
const RE2 = require('re2');

'one\r\ntwo'.match(/.+/g); // ['one', 'two']
'one\r\ntwo'.match(new RE2('.+', 'g')); // ['one\r', 'two']
```

To match the same characters as `RegExp`, write `[^\n\r\u2028\u2029]`. With the `s` flag, `.` matches every character in both engines.

### Line anchors: `^` and `$` with the `m` flag

With the `m` flag, `^` and `$` match at the start and end of each line, as well as of the text. RE2 ends a line only at `\n`. The built-in `RegExp` also ends one at `\r`, U+2028, and U+2029:

```js
const RE2 = require('re2');

'one\r\ntwo'.match(/^\w+$/gm); // ['one', 'two']
'one\r\ntwo'.match(new RE2('^\\w+$', 'gm')); // ['two']
```

If your text can have Windows line endings, convert them to `\n` before matching.

### Word boundaries: `\b` and `\B` with the `i` flag

RE2's `\b` is an ASCII word boundary, so it counts only `[0-9A-Za-z_]` as word characters. With the `i` and `u` flags, the built-in `RegExp` also counts two characters that fold to ASCII letters: U+017F (ſ, Latin small letter long s) folds to `s`, and U+212A (K, Kelvin sign) folds to `k`. With the `i` flag, `\b` and `\B` disagree next to these two characters:

```js
const RE2 = require('re2');

/\b/iu.test('\u212a'); // true
new RE2('\\b', 'i').test('\u212a'); // false
```

### Negated properties: `\P{…}` with the `i` flag

RE2 reads general categories and scripts itself, such as `\P{Lu}` and `\P{Script=Greek}`. With the `i` flag, it adds the other case of each letter to the category, and then negates the result. The built-in `RegExp` with the `u` flag negates first, so a letter matches when either of its cases is outside the category:

```js
const RE2 = require('re2');

'aA1'.match(/\P{Lu}/giu); // ['a', 'A', '1']
'aA1'.match(new RE2('\\P{Lu}', 'gi')); // ['1']
```

`RegExp` with the `v` flag gives the same result as `RE2`. Other properties, such as `\P{Uppercase}`, follow `RegExp` with the `u` flag.

### Groups inside a repetition

When a group is inside a repeated part of a pattern, the built-in `RegExp` clears the group at the start of each repetition. RE2 keeps the text that the group matched last:

```js
const RE2 = require('re2');

/(?:(a)|b)*/.exec('ab')[1]; // undefined
new RE2('(?:(a)|b)*').exec('ab')[1]; // 'a'
```

The engines also differ when the repeated part can match an empty string. `RegExp` rejects an empty repetition and tries the next alternative, and RE2 stops there:

```js
const RE2 = require('re2');

/(?:|a)*/.exec('a')[0]; // 'a'
new RE2('(?:|a)*').exec('a')[0]; // ''
```
