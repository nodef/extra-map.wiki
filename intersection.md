Gives entries present in both objects. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [union], [intersection], [difference], [symmetricDifference], [isDisjoint].

```javascript
object.intersection(x, y, [fn]);
// x:  an object
// y:  another object
// fn: combine function (a, b)
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: 3, d: 4};
var y = {b: 20, c: 30, e: 50};
object.intersection(x, y);
// { b: 2, c: 3 }

object.intersection(x, y, (a, b) => b);
// { b: 20, c: 30 }
```

### references

- [Data.Set.intersection: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:intersection)
- [Set.intersection: Python](https://www.programiz.com/python-programming/methods/set/intersection)
- [_.intersection: lodash](https://lodash.com/docs/4.17.15#intersection)
- [_.intersectionBy: lodash](https://lodash.com/docs/4.17.15#intersectionBy)
- [_.intersectionWith: lodash](https://lodash.com/docs/4.17.15#intersectionWith)
- [Array.intersect: sugarjs](https://sugarjs.com/docs/#/Array/intersect)

[:running:]: https://npm.runkit.com/@extra-object/intersection
[:package:]: https://www.npmjs.com/package/@extra-object/intersection
[:moon:]: https://www.npmjs.com/package/@extra-object/intersection.min
[:ledger:]: https://unpkg.com/@extra-object/intersection/
[union]: https://github.com/nodef/extra-object/wiki/union
[intersection]: https://github.com/nodef/extra-object/wiki/intersection
[difference]: https://github.com/nodef/extra-object/wiki/difference
[symmetricDifference]: https://github.com/nodef/extra-object/wiki/symmetricDifference
[isDisjoint]: https://github.com/nodef/extra-object/wiki/isDisjoint
[:vhs:]: https://asciinema.org/a/338738
