Check if map has a subset.

> Alternatives: [has], [hasValue], [hasEntry], [hasSubset], [hasPath].<br>
> Similar: [randomSubset], [subsets], [hasSubset].

<br>

```javascript
function hasSubset(x, y, fc, fm)
// x:  a map
// y:  search subset
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2], ['c', 3], ['d', 4]]);
var y = new Map([['b', 2], ['d', 4]]);
map.hasSubset(x, y);
// → true

var y = new Map([['b', -2], ['d', -4]]);
map.hasSubset(x, y);
// → false

map.hasSubset(x, y, (a, b) => Math.abs(a) - Math.abs(b));
// → true

map.hasSubset(x, y, null, v => Math.abs(v));
// → true
```

<br>
<br>


## References

- [Data.List.isSubsequenceOf: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isSubsequenceOf)
- [List-Extra.isSubsequenceOf: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isSubsequenceOf)


[has]: https://github.com/nodef/extra-map/wiki/has
[hasValue]: https://github.com/nodef/extra-map/wiki/hasValue
[hasEntry]: https://github.com/nodef/extra-map/wiki/hasEntry
[hasSubset]: https://github.com/nodef/extra-map/wiki/hasSubset
[hasPath]: https://github.com/nodef/extra-map/wiki/hasPath
[randomSubset]: https://github.com/nodef/extra-map/wiki/randomSubset
[subsets]: https://github.com/nodef/extra-map/wiki/subsets
