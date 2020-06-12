Checks if map has a submap. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [subobject], [subobjects], [isSubobject].

```javascript
map.isSubmap(x, y, [fc], [fm]);
// x:  a map
// y:  submap?
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2], ['c', 3], ['d', 4]]);
var y = new Map([['b', 2], ['d', 4]]);
map.isSubmap(x, y);
// true

var y = new Map([['b', -2], ['d', -4]]);
map.isSubmap(x, y);
// false

map.isSubmap(x, y, (a, b) => Math.abs(a) - Math.abs(b));
// true

map.isSubmap(x, y, null, v => Math.abs(v));
// true
```

### references

- [Data.List.isSubsequenceOf: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isSubsequenceOf)
- [List-Extra.isSubsequenceOf: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isSubsequenceOf)

[:running:]: https://npm.runkit.com/@extra-map/is-subobject
[:package:]: https://www.npmjs.com/package/@extra-map/is-subobject
[:moon:]: https://www.npmjs.com/package/@extra-map/is-subobject.min
[:ledger:]: https://unpkg.com/@extra-map/is-subobject/
[subobject]: https://github.com/nodef/extra-map/wiki/subobject
[subobjects]: https://github.com/nodef/extra-map/wiki/subobjects
[isSubobject]: https://github.com/nodef/extra-map/wiki/isSubobject
[:vhs:]: https://asciinema.org/a/338748
[:running:]: https://npm.runkit.com/@extra-map/is-submap
[:package:]: https://www.npmjs.com/package/@extra-map/is-submap
[:moon:]: https://www.npmjs.com/package/@extra-map/is-submap.min
[:ledger:]: https://unpkg.com/@extra-map/is-submap/
