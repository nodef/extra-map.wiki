Finds keys with given value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [searchValue], [searchValueAll].<br>
> Similar: [search], [searchValue].

<br>

```javascript
map.searchValueAll(x, v, [fc], [fm]);
// x:  a map
// v:  search value
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 1], ["b", -2], ["c", 3], ["d", 2], ["e", 5]]);
map.searchValueAll(x, 2);
// [ "d" ]                                        ^

map.searchValueAll(x, 2, (a, b) => Math.abs(a) - Math.abs(b));
// [ "b", "d" ]               ^                   ^

map.searchValueAll(x, 2, null, v => Math.abs(v));
// [ "b", "d" ]               ^                   ^
```

<br>
<br>


## References

- [List-Extra.elemIndices: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndices)
- [iterable-binsearch: @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)

[:running:]: https://npm.runkit.com/@extra-map/search-value-all
[:package:]: https://www.npmjs.com/package/@extra-map/search-value-all
[:moon:]: https://www.npmjs.com/package/@extra-map/search-value-all.min
[:ledger:]: https://unpkg.com/@extra-map/search-value-all/
[searchValue]: https://github.com/nodef/extra-map/wiki/searchValue
[searchValueAll]: https://github.com/nodef/extra-map/wiki/searchValueAll
[search]: https://github.com/nodef/extra-map/wiki/search
[:vhs:]: https://asciinema.org/a/339050
