Finds key of an entry passing a test. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [search], [searchAll].<br>
> Similar: [find], [search], [searchValue].

```javascript
object.search(x, fn, [ths]);
// x:   an object
// fn:  test function (v, k, x)
// ths: this argument
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2], ['c', 3], ['d', 2]]);
map.search(x, v => v === 2);
// 'b'                       ^

map.search(x, v => v === 4);
// undefined
```

### references

- [List-Extra.elemIndex: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndex)
- [iterable-binsearch: @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)

[:running:]: https://npm.runkit.com/@extra-map/search
[:package:]: https://www.npmjs.com/package/@extra-map/search
[:moon:]: https://www.npmjs.com/package/@extra-map/search.min
[:ledger:]: https://unpkg.com/@extra-map/search/
[search]: https://github.com/nodef/extra-map/wiki/search
[searchAll]: https://github.com/nodef/extra-map/wiki/searchAll
[searchValue]: https://github.com/nodef/extra-map/wiki/searchValue
[find]: https://github.com/nodef/extra-map/wiki/find
[:vhs:]: https://asciinema.org/a/338769
