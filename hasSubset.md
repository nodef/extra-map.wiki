Checks if map has a subset. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [subset], [subsets], [isSubset].

```javascript
map.isSubset(x, y, [fc], [fm]);
// x:  a map
// y:  subset?
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2], ['c', 3], ['d', 4]]);
var y = new Map([['b', 2], ['d', 4]]);
map.hasSubset(x, y);
// true

var y = new Map([['b', -2], ['d', -4]]);
map.hasSubset(x, y);
// false

map.hasSubset(x, y, (a, b) => Math.abs(a) - Math.abs(b));
// true

map.hasSubset(x, y, null, v => Math.abs(v));
// true
```

### references

- [Data.List.isSubsequenceOf: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isSubsequenceOf)
- [List-Extra.isSubsequenceOf: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isSubsequenceOf)

[subset]: https://github.com/nodef/extra-map/wiki/subset
[subsets]: https://github.com/nodef/extra-map/wiki/subsets
[isSubset]: https://github.com/nodef/extra-map/wiki/isSubset
[:running:]: https://npm.runkit.com/@extra-map/is-subset
[:vhs:]: https://asciinema.org/a/341107
[:package:]: https://www.npmjs.com/package/@extra-map/is-subset
[:moon:]: https://www.npmjs.com/package/@extra-map/is-subset.min
[:ledger:]: https://unpkg.com/@extra-map/is-subset/
