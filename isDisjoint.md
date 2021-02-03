Checks if maps have no common keys. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [union], [intersection], [difference], [symmetricDifference], [isDisjoint].

<br>

```javascript
map.isDisjoint(x, y);
// x: a map
// y: another map
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 1], ["b", 2], ["c", 3]]);
var y = new Map([["c", 3], ["d", 4]]);
map.isDisjoint(x, y);
// false

var y = new Map([["d", 4]]);
map.isDisjoint(x, y);
// true
```

<br>
<br>


## References

- [Data.Set.disjoint: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:disjoint)
- [Set.isdisjoint: Python](https://www.programiz.com/python-programming/methods/set/isdisjoint)

[:running:]: https://npm.runkit.com/@extra-map/is-disjoint
[:package:]: https://www.npmjs.com/package/@extra-map/is-disjoint
[:moon:]: https://www.npmjs.com/package/@extra-map/is-disjoint.min
[:ledger:]: https://unpkg.com/@extra-map/is-disjoint/
[union]: https://github.com/nodef/extra-map/wiki/union
[intersection]: https://github.com/nodef/extra-map/wiki/intersection
[difference]: https://github.com/nodef/extra-map/wiki/difference
[symmetricDifference]: https://github.com/nodef/extra-map/wiki/symmetricDifference
[isDisjoint]: https://github.com/nodef/extra-map/wiki/isDisjoint
[:vhs:]: https://asciinema.org/a/339020
