Finds key of first entry not passing a test. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [scanWhile], [scanUntil].

```javascript
object.scanWhile(x, fn, [ths]);
// x:   an object
// fn:  test function (v, k, x)
// ths: this argument
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2], ['c', 3], ['d', 2]]);
map.scanWhile(x, v => v % 2 !== 0);
// 'b'                       ^

map.scanWhile(x, v => v % 8 !== 0);
// undefined
```

### references

- [List-Extra.elemIndex: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndex)
- [iterable-binsearch: @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)

[:running:]: https://npm.runkit.com/@extra-map/search-while
[:package:]: https://www.npmjs.com/package/@extra-map/search-while
[:moon:]: https://www.npmjs.com/package/@extra-map/search-while.min
[:ledger:]: https://unpkg.com/@extra-map/search-while/
[scanWhile]: https://github.com/nodef/extra-map/wiki/scanWhile
[scanUntil]: https://github.com/nodef/extra-map/wiki/scanUntil
[:running:]: https://npm.runkit.com/@extra-map/scan-while
[:package:]: https://www.npmjs.com/package/@extra-map/scan-while
[:moon:]: https://www.npmjs.com/package/@extra-map/scan-while.min
[:ledger:]: https://unpkg.com/@extra-map/scan-while/
[:vhs:]: https://asciinema.org/a/338768
