Finds key of first entry passing a test. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [scanWhile], [scanUntil].

```javascript
object.scanUntil(x, fn, [ths]);
// x:   an object
// fn:  test function (v, k, x)
// ths: this argument
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: 3, d: 2};
object.scanUntil(x, v => v % 2 === 0);
// 'b'         ^

object.scanUntil(x, v => v % 8 === 0);
// null
```

### references

- [List-Extra.elemIndex: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndex)
- [iterable-binsearch: @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)

[:running:]: https://npm.runkit.com/@extra-object/search-until
[:package:]: https://www.npmjs.com/package/@extra-object/search-until
[:moon:]: https://www.npmjs.com/package/@extra-object/search-until.min
[:ledger:]: https://unpkg.com/@extra-object/search-until/
[scanWhile]: https://github.com/nodef/extra-object/wiki/scanWhile
[scanUntil]: https://github.com/nodef/extra-object/wiki/scanUntil
[:running:]: https://npm.runkit.com/@extra-object/scan-until
[:package:]: https://www.npmjs.com/package/@extra-object/scan-until
[:moon:]: https://www.npmjs.com/package/@extra-object/scan-until.min
[:ledger:]: https://unpkg.com/@extra-object/scan-until/
[:vhs:]: https://asciinema.org/a/338767
