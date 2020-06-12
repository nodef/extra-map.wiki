Checks if objects have no common keys. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [union], [intersection], [difference], [symmetricDifference], [isDisjoint].

```javascript
object.isDisjoint(x, y);
// x: an object
// y: another object
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: 3};
object.isDisjoint(x, {c: 3, d: 4});
// false

object.isDisjoint(x, {d: 4});
// true
```

### references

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
[:vhs:]: https://asciinema.org/a/338742
