Gives entries of object not present in another. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [union], [intersection], [difference], [symmetricDifference], [isDisjoint].

```javascript
object.difference(x, y);
// x: an object
// y: another object
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: 3, d: 4, e: 5};
var y = {b: 2, d: 4};
object.difference(x, y);
// { a: 1, c: 3, e: 5 }

var y = {b: -2, d: -4};
object.difference(x, y);
// { a: 1, c: 3, e: 5 }
```

### references

- [Data.List.\\: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:-92--92-)
- [Data.Set.difference: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:difference)
- [Set.difference: Python](https://www.programiz.com/python-programming/methods/set/difference)
- [_.difference: lodash](https://lodash.com/docs/4.17.15#difference)
- [_.differenceBy: lodash](https://lodash.com/docs/4.17.15#differenceBy)
- [_.differenceWith: lodash](https://lodash.com/docs/4.17.15#differenceWith)
- [Array.remove: sugarjs](https://sugarjs.com/docs/#/Array/remove)

[:running:]: https://npm.runkit.com/@extra-object/difference
[:package:]: https://www.npmjs.com/package/@extra-object/difference
[:moon:]: https://www.npmjs.com/package/@extra-object/difference.min
[:ledger:]: https://unpkg.com/@extra-object/difference/
[union]: https://github.com/nodef/extra-object/wiki/union
[intersection]: https://github.com/nodef/extra-object/wiki/intersection
[difference]: https://github.com/nodef/extra-object/wiki/difference
[symmetricDifference]: https://github.com/nodef/extra-object/wiki/symmetricDifference
[isDisjoint]: https://github.com/nodef/extra-object/wiki/isDisjoint
[:vhs:]: https://asciinema.org/a/338719
