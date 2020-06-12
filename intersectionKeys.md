Gives keys present in all objects. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [unionKeys], [intersectionKeys].

```javascript
object.intersectionKeys(...xs);
// xs: objects
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: 3, d: 4};
var y = {b: 20, c: 30, e: 50};
object.intersectionKeys(x, y);
// Set(2) { 'b', 'c' }
```

### references

- [Data.Set.intersection: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:intersection)
- [Set.intersection: Python](https://www.programiz.com/python-programming/methods/set/intersection)
- [_.intersection: lodash](https://lodash.com/docs/4.17.15#intersection)
- [_.intersectionBy: lodash](https://lodash.com/docs/4.17.15#intersectionBy)
- [_.intersectionWith: lodash](https://lodash.com/docs/4.17.15#intersectionWith)
- [Array.intersect: sugarjs](https://sugarjs.com/docs/#/Array/intersect)

[:running:]: https://npm.runkit.com/@extra-object/intersection-keys
[:package:]: https://www.npmjs.com/package/@extra-object/intersection-keys
[:moon:]: https://www.npmjs.com/package/@extra-object/intersection-keys.min
[:ledger:]: https://unpkg.com/@extra-object/intersection-keys/
[unionKeys]: https://github.com/nodef/extra-object/wiki/unionKeys
[intersectionKeys]: https://github.com/nodef/extra-object/wiki/intersectionKeys
[:vhs:]: https://asciinema.org/a/338739
