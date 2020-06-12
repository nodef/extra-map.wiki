Combines entries from objects. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [cartesianProduct], [zip].

```javascript
object.zip(xs, [fm], [ft], [vd]);
// xs: objects
// fm: map function (vs, k, null)
// ft: till function (dones) (some)
// vd: default value
```

```javascript
const map = require('extra-map');
const array = require('extra-array');

var x = new Map([['a', 1], ['b', 2], ['c', 3]]);
var y = new Map([['a', 10], ['b', 20]]);
map.zip([x, y]);
// Map(2) { 'a' => [ 1, 10 ], 'b' => [ 2, 20 ] } (shortest)

map.zip([x, y], ([a, b]) => a + b);
// Map(2) { 'a' => 11, 'b' => 22 }

map.zip([x, y], null, array.some);
// Map(2) { 'a' => [ 1, 10 ], 'b' => [ 2, 20 ] } (shortest)

map.zip([x, y], null, array.every, 0);
// Map(3) { 'a' => [ 1, 10 ], 'b' => [ 2, 20 ], 'c' => [ 3, 0 ] } (longest)

map.zip([x, y], null, array.head, 0);
// Map(3) { 'a' => [ 1, 10 ], 'b' => [ 2, 20 ], 'c' => [ 3, 0 ] } (first)
```

### references

- [Data.List.zipWith: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:zipWith)
- [List-Extra.zip: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#zip)
- [zip: Python](https://www.programiz.com/python-programming/methods/built-in/zip)
- [itertools.zip_longest: Python](https://docs.python.org/3/library/itertools.html#itertools.zip_longest)
- [zip: Ruby](https://apidock.com/ruby/Array/zip)
- [_.zip: lodash](https://lodash.com/docs/4.17.15#zip)
- [_.zipWith: lodash](https://lodash.com/docs/4.17.15#zipWith)
- [Array.zip: sugarjs](https://sugarjs.com/docs/#/Array/zip)

[:running:]: https://npm.runkit.com/@extra-map/zip
[:package:]: https://www.npmjs.com/package/@extra-map/zip
[:moon:]: https://www.npmjs.com/package/@extra-map/zip.min
[:ledger:]: https://unpkg.com/@extra-map/zip/
[cartesianProduct]: https://github.com/nodef/extra-map/wiki/cartesianProduct
[zip]: https://github.com/nodef/extra-map/wiki/zip
[:vhs:]: https://asciinema.org/a/338792
