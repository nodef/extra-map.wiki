Checks if object has a subobject. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [subobject], [subobjects], [isSubobject].

```javascript
object.isSubobject(x, y, [fc], [fm]);
// x:  an object
// y:  subobject?
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: 3, d: 4};
var y = {b: 2, d: 4};
object.isSubobject(x, y);
// true

var y = {b: -2, d: -4};
object.isSubobject(x, y);
// false

object.isSubobject(x, y, (a, b) => Math.abs(a) - Math.abs(b));
// true

object.isSubobject(x, y, null, v => Math.abs(v));
// true
```

### references

- [Data.List.isSubsequenceOf: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isSubsequenceOf)
- [List-Extra.isSubsequenceOf: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isSubsequenceOf)

[:running:]: https://npm.runkit.com/@extra-object/is-subobject
[:package:]: https://www.npmjs.com/package/@extra-object/is-subobject
[:moon:]: https://www.npmjs.com/package/@extra-object/is-subobject.min
[:ledger:]: https://unpkg.com/@extra-object/is-subobject/
[subobject]: https://github.com/nodef/extra-object/wiki/subobject
[subobjects]: https://github.com/nodef/extra-object/wiki/subobjects
[isSubobject]: https://github.com/nodef/extra-object/wiki/isSubobject
[:vhs:]: https://asciinema.org/a/338748
