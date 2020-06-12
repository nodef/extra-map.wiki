Lists all possible subobjects. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [subobject], [subobjects], [isSubobject].

```javascript
object.subobjects(x, [n]);
// x: an object
// n: number of entries (-1 => any)
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2]]);
[...map.submaps(x)];
// [
//   Map(0) {},
//   Map(1) { 'a' => 1 },
//   Map(1) { 'b' => 2 },
//   Map(2) { 'a' => 1, 'b' => 2 }
// ]

var x = new Map([['a', 1], ['b', 2], ['c', 3]]);
[...map.submaps(x)];
// [
//   Map(0) {},
//   Map(1) { 'a' => 1 },
//   Map(1) { 'b' => 2 },
//   Map(2) { 'a' => 1, 'b' => 2 },
//   Map(1) { 'c' => 3 },
//   Map(2) { 'a' => 1, 'c' => 3 },
//   Map(2) { 'b' => 2, 'c' => 3 },
//   Map(3) { 'a' => 1, 'b' => 2, 'c' => 3 }
// ]
```

### references

- [Data.List.subsequences: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:subsequences)

[:running:]: https://npm.runkit.com/@extra-map/subobjects
[:package:]: https://www.npmjs.com/package/@extra-map/subobjects
[:moon:]: https://www.npmjs.com/package/@extra-map/subobjects.min
[:ledger:]: https://unpkg.com/@extra-map/subobjects/
[subobject]: https://github.com/nodef/extra-map/wiki/subobject
[subobjects]: https://github.com/nodef/extra-map/wiki/subobjects
[isSubobject]: https://github.com/nodef/extra-map/wiki/isSubobject
[:vhs:]: https://asciinema.org/a/338780
