# slug

[![BloodPkg](https://bloodpkg.org/badge/sv1ffff/slug.svg)](https://bloodpkg.org/pkg/sv1ffff/slug/)

Turns a title into a url slug, and keeps Arabic readable instead of dropping
it.

```
blood-0-0-26-release-notes
تقرير-الأسبوع-عن-الأداء
cafe-creme-strasse
```

## Install

```sh
blood pkg add slug
```

## Use it

This program slugs three titles and prints the result. It runs as written, in
a package whose `entry` is `slug.main`.

```blood
namespace slug

pub fn main() -> u8 needs { std.sys.Stdio } fails { std.sys.IoError } {
    let out = std.io.StdoutWriter.new()
    out.write_str("${slug("Blood 0.0.26 - release notes")}\n")?
    out.write_str("${slug("تقرير الأسبوع عن الأداء")}\n")?
    out.write_str("${slug("Café, Crème & Straße")}\n")?
    out.flush()?
    0
}
```

That prints:

```
blood-0-0-26-release-notes
تقرير-الأسبوع-عن-الأداء
cafe-creme-strasse
```

## What it does with each character

| Input | Becomes |
| --- | --- |
| `A` to `Z` | the lowercase letter, unless you ask to keep case |
| `a` to `z`, `0` to `9` | kept |
| Arabic letters | kept as they are |
| Arabic-Indic digits `٠` to `٩` | `0` to `9` |
| Harakat and tatweel | dropped, with no gap left behind |
| Latin letters with accents | folded: `é` to `e`, `ü` to `u` |
| `ß` | `ss` |
| An apostrophe | dropped, so `O'Brien` is `obrien` |
| Anything else | one separator between words |

Runs of separators collapse, and a slug never starts or ends with one.

## Options

```blood
slug(text)                        // dash, lowercase, no limit
slug_with(text, Options.underscore())
```

```blood
let o = Options.dash()
o.keep_case = true     // "Hello-World"
o.max_bytes = 40       // stop at a word boundary before 40 bytes
```

`max_bytes` counts bytes, not characters, because a url limit counts bytes.
A slug is cut between words, never in the middle of one.

## Tests

```sh
blood test
```

Fourteen tests, offline. They cover Latin titles, accents, apostrophes,
punctuation, an empty title, Arabic titles, harakat and tatweel removal,
Arabic-Indic digits, mixed Arabic and Latin in one title, both separators,
keeping case, and the byte limit landing on a word boundary.

## Limits

- No transliteration. Arabic stays Arabic rather than becoming Latin letters,
  because a transliteration is a guess about how someone wants to spell their
  own language. If you want Latin, transliterate before you call this.
- No deduplication. Two different titles can give the same slug; adding a
  number to make it unique is the caller's job.
- The fold table covers Latin-1 and the common Latin Extended letters, not
  every script.
- Persian and Urdu letters that share the Arabic block are kept, but their
  own forms are not normalized.

## License

MIT. See LICENSE.
