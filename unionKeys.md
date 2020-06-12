Gives keys present in any object. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [unionKeys], [intersectionKeys].

```javascript
object.unionKeys(...xs);
// xs: objects
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: 3, d: 4};
var y = {b: 20, c: 30, e: 50};
object.unionKeys(x, y);
// Set(5) { 'a', 'b', 'c', 'd', 'e' }
```

### references

- [Data.Set.union: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:union)
- [Set.union: Python](https://www.programiz.com/python-programming/methods/set/union)
- [_.union: lodash](https://lodash.com/docs/4.17.15#union)
- [_.unionBy: lodash](https://lodash.com/docs/4.17.15#unionBy)
- [_.unionWith: lodash](https://lodash.com/docs/4.17.15#unionWith)
- [Array.union: sugarjs](https://sugarjs.com/docs/#/Array/union)

[:running:]: https://npm.runkit.com/@extra-object/union-keys
[:package:]: https://www.npmjs.com/package/@extra-object/union-keys
[:moon:]: https://www.npmjs.com/package/@extra-object/union-keys.min
[:ledger:]: https://unpkg.com/@extra-object/union-keys/
[unionKeys]: https://github.com/nodef/extra-object/wiki/unionKeys
[intersectionKeys]: https://github.com/nodef/extra-object/wiki/intersectionKeys
[:vhs:]: https://asciinema.org/a/338789
