Lists all possible subobjects. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [subobject], [subobjects], [isSubobject].

```javascript
object.subobjects(x, [n]);
// x: an object
// n: number of entries (-1 => any)
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2};
[...object.subobjects(x)];
// [ {}, { a: 1 }, { b: 2 }, { a: 1, b: 2 } ]

var x = {a: 1, b: 2, c: 3};
[...object.subobjects(x)];
// [
//   {},
//   { a: 1 },
//   { b: 2 },
//   { a: 1, b: 2 },
//   { c: 3 },
//   { a: 1, c: 3 },
//   { b: 2, c: 3 },
//   { a: 1, b: 2, c: 3 }
// ]
```

### references

- [Data.List.subsequences: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:subsequences)

[:running:]: https://npm.runkit.com/@extra-object/subobjects
[:package:]: https://www.npmjs.com/package/@extra-object/subobjects
[:moon:]: https://www.npmjs.com/package/@extra-object/subobjects.min
[:ledger:]: https://unpkg.com/@extra-object/subobjects/
[subobject]: https://github.com/nodef/extra-object/wiki/subobject
[subobjects]: https://github.com/nodef/extra-object/wiki/subobjects
[isSubobject]: https://github.com/nodef/extra-object/wiki/isSubobject
[:vhs:]: https://asciinema.org/a/338780
