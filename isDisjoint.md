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

[:running:]: https://npm.runkit.com/@extra-object/is-disjoint
[:package:]: https://www.npmjs.com/package/@extra-object/is-disjoint
[:moon:]: https://www.npmjs.com/package/@extra-object/is-disjoint.min
[:ledger:]: https://unpkg.com/@extra-object/is-disjoint/
[union]: https://github.com/nodef/extra-object/wiki/union
[intersection]: https://github.com/nodef/extra-object/wiki/intersection
[difference]: https://github.com/nodef/extra-object/wiki/difference
[symmetricDifference]: https://github.com/nodef/extra-object/wiki/symmetricDifference
[isDisjoint]: https://github.com/nodef/extra-object/wiki/isDisjoint
[:vhs:]: https://asciinema.org/a/338742
