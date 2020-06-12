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
const object = require('extra-object');

var x = {a: 1, b: 2, c: 3, d: 4};
object.partition(x, v => v % 2 == 0);
// [ { b: 2, d: 4 }, { a: 1, c: 3 } ]

var x = {a: 1, b: 2, c: 3, d: 4, e: 5};
object.partition(x, v => v % 2 == 1);
// [ { a: 1, c: 3, e: 5 }, { b: 2, d: 4 } ]
```

### references

- [Data.List.partition: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:partition)

[:running:]: https://npm.runkit.com/@extra-object/partition
[:package:]: https://www.npmjs.com/package/@extra-object/partition
[:moon:]: https://www.npmjs.com/package/@extra-object/partition.min
[:ledger:]: https://unpkg.com/@extra-object/partition/
[partition]: https://github.com/nodef/extra-object/wiki/partition
[partitionAs]: https://github.com/nodef/extra-object/wiki/partitionAs
[:vhs:]: https://asciinema.org/a/338757
