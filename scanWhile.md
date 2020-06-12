Finds key of first entry not passing a test. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [scanWhile], [scanUntil].

```javascript
object.scanWhile(x, fn, [ths]);
// x:   an object
// fn:  test function (v, k, x)
// ths: this argument
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: 3, d: 2};
object.scanWhile(x, v => v % 2 !== 0);
// 'b'         ^

object.scanWhile(x, v => v % 8 !== 0);
// null
```

### references

- [List-Extra.elemIndex: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndex)
- [iterable-binsearch: @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)

[:running:]: https://npm.runkit.com/@extra-object/search-while
[:package:]: https://www.npmjs.com/package/@extra-object/search-while
[:moon:]: https://www.npmjs.com/package/@extra-object/search-while.min
[:ledger:]: https://unpkg.com/@extra-object/search-while/
[scanWhile]: https://github.com/nodef/extra-object/wiki/scanWhile
[scanUntil]: https://github.com/nodef/extra-object/wiki/scanUntil
[:running:]: https://npm.runkit.com/@extra-object/scan-while
[:package:]: https://www.npmjs.com/package/@extra-object/scan-while
[:moon:]: https://www.npmjs.com/package/@extra-object/scan-while.min
[:ledger:]: https://unpkg.com/@extra-object/scan-while/
[:vhs:]: https://asciinema.org/a/338768
