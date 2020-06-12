Segregates values by similarity. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [partition], [partitionAs].

```javascript
object.partitionAs(x, fn, [ths]);
// x:   an object
// fn:  map function (v, k, x)
// ths: this argument
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2], ['c', 3], ['d', 4]]);
map.partitionAs(x, v => v % 2 == 0);
// Map(2) {
//   false => Map(2) { 'a' => 1, 'c' => 3 },
//   true => Map(2) { 'b' => 2, 'd' => 4 }
// }

var x = new Map([['a', 1], ['b', 2], ['c', 3], ['d', 4], ['e', 5]]);
map.partitionAs(x, v => v % 3);
// Map(3) {
//   1 => Map(2) { 'a' => 1, 'd' => 4 },
//   2 => Map(2) { 'b' => 2, 'e' => 5 },
//   0 => Map(1) { 'c' => 3 }
// }
```

### references

- [Data.List.partition: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:partition)

[:running:]: https://npm.runkit.com/@extra-map/partition-as
[:package:]: https://www.npmjs.com/package/@extra-map/partition-as
[:moon:]: https://www.npmjs.com/package/@extra-map/partition-as.min
[:ledger:]: https://unpkg.com/@extra-map/partition-as/
[partition]: https://github.com/nodef/extra-map/wiki/partition
[partitionAs]: https://github.com/nodef/extra-map/wiki/partitionAs
[:vhs:]: https://asciinema.org/a/338758
