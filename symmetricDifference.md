Gives entries not present in both objects. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [union], [intersection], [difference], [symmetricDifference], [isDisjoint].

```javascript
object.symmetricDifference(x, y);
// x: an object
// y: another object
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: 3, d: 4};
var y = {c: 30, d: 40, e: 50, f: 60};
object.symmetricDifference(x, y);
// { a: 1, b: 2, e: 50, f: 60 }

var y = {d: 40, e: 50, f: 60};
object.symmetricDifference(x, y);
// { a: 1, b: 2, c: 3, e: 50, f: 60 }
```

### references

- [Data.List.\\: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:-92--92-)
- [Data.Set.difference: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:difference)
- [Set.difference: Python](https://www.programiz.com/python-programming/methods/set/difference)
- [_.difference: lodash](https://lodash.com/docs/4.17.15#difference)
- [_.differenceBy: lodash](https://lodash.com/docs/4.17.15#differenceBy)
- [_.differenceWith: lodash](https://lodash.com/docs/4.17.15#differenceWith)
- [Array.remove: sugarjs](https://sugarjs.com/docs/#/Array/remove)

[:running:]: https://npm.runkit.com/@extra-object/symmetric-difference
[:package:]: https://www.npmjs.com/package/@extra-object/symmetric-difference
[:moon:]: https://www.npmjs.com/package/@extra-object/symmetric-difference.min
[:ledger:]: https://unpkg.com/@extra-object/symmetric-difference/
[union]: https://github.com/nodef/extra-object/wiki/union
[intersection]: https://github.com/nodef/extra-object/wiki/intersection
[difference]: https://github.com/nodef/extra-object/wiki/difference
[symmetricDifference]: https://github.com/nodef/extra-object/wiki/symmetricDifference
[isDisjoint]: https://github.com/nodef/extra-object/wiki/isDisjoint
[:vhs:]: https://asciinema.org/a/338783
