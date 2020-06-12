Segregates values by test result. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [partition], [partitionAs].

```javascript
object.partition(x, fn, [ths]);
// x:   an object
// fn:  test function (v, k, x)
// ths: this argument
// --> [satisfies, doesnt]
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2], ['c', 3], ['d', 4]]);
map.partition(x, v => v % 2 == 0);
// [ Map(2) { 'b' => 2, 'd' => 4 }, Map(2) { 'a' => 1, 'c' => 3 } ]

var x = new Map([['a', 1], ['b', 2], ['c', 3], ['d', 4], ['e', 5]]);
map.partition(x, v => v % 2 == 1);
// [
//   Map(3) { 'a' => 1, 'c' => 3, 'e' => 5 },
//   Map(2) { 'b' => 2, 'd' => 4 }
// ]
```

### references

- [Data.List.partition: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:partition)

[:running:]: https://npm.runkit.com/@extra-map/partition
[:package:]: https://www.npmjs.com/package/@extra-map/partition
[:moon:]: https://www.npmjs.com/package/@extra-map/partition.min
[:ledger:]: https://unpkg.com/@extra-map/partition/
[partition]: https://github.com/nodef/extra-map/wiki/partition
[partitionAs]: https://github.com/nodef/extra-map/wiki/partitionAs
[:vhs:]: https://asciinema.org/a/338757
