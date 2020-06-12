Finds key with given value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [searchValue], [searchValueAll].<br>
> Similar: [search], [searchValue].

```javascript
object.searchValue(x, v, [fc], [fm]);
// x:  an object
// v:  search value
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: -2, c: 3, d: 2, e: 5};
object.searchValue(x, 2);
// 'd'                      ^

object.searchValue(x, 2, (a, b) => Math.abs(a) - Math.abs(b));
// 'b'         ^

object.searchValue(x, 2, null, v => Math.abs(v));
// 'b'         ^
```

### references

- [List-Extra.elemIndex: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndex)
- [iterable-binsearch: @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)

[:running:]: https://npm.runkit.com/@extra-object/search-value
[:package:]: https://www.npmjs.com/package/@extra-object/search-value
[:moon:]: https://www.npmjs.com/package/@extra-object/search-value.min
[:ledger:]: https://unpkg.com/@extra-object/search-value/
[searchValue]: https://github.com/nodef/extra-object/wiki/searchValue
[searchValueAll]: https://github.com/nodef/extra-object/wiki/searchValueAll
[search]: https://github.com/nodef/extra-object/wiki/search
[:vhs:]: https://asciinema.org/a/338771
