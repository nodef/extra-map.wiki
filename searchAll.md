Finds keys of entries passing a test. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [search], [searchAll].<br>
> Similar: [search], [searchValue].

```javascript
object.searchAll(x, fn, [ths]);
// x:   an object
// fn:  test function (v, k, x)
// ths: this argument
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2], ['c', 3], ['d', -2]]);
map.searchAll(x, v => v === 2);
// [ 'b' ]                   ^

map.searchAll(x, v => Math.abs(v) === 2);
// [ 'b', 'd' ]              ^                   ^
```

### references

- [List-Extra.elemIndices: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndices)
- [iterable-binsearch: @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)

[:running:]: https://npm.runkit.com/@extra-map/search-all
[:package:]: https://www.npmjs.com/package/@extra-map/search-all
[:moon:]: https://www.npmjs.com/package/@extra-map/search-all.min
[:ledger:]: https://unpkg.com/@extra-map/search-all/
[search]: https://github.com/nodef/extra-map/wiki/search
[searchAll]: https://github.com/nodef/extra-map/wiki/searchAll
[searchValue]: https://github.com/nodef/extra-map/wiki/searchValue
[:vhs:]: https://asciinema.org/a/338770
