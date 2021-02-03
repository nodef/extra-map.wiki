Segregates values by test result.
[:package:](https://www.npmjs.com/package/@extra-map/partition)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-map)
[:running:](https://npm.runkit.com/@extra-map/partition)
[:vhs:](https://asciinema.org/a/339035)
[:moon:](https://www.npmjs.com/package/@extra-map/partition.min)
[:scroll:](https://unpkg.com/@extra-map/partition/)
[:newspaper:](https://nodef.github.io/extra-map/)
[:blue_book:](https://github.com/nodef/extra-map/wiki/)

> Alternatives: [partition], [partitionAs].

<br>

```javascript
map.partition(x, ft);
// x:  a map
// ft: test function (v, k, x)
// → [satisfies, doesnt]
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 1], ["b", 2], ["c", 3], ["d", 4]]);
map.partition(x, v => v % 2 == 0);
// [ Map(2) { "b" => 2, "d" => 4 }, Map(2) { "a" => 1, "c" => 3 } ]

var x = new Map([["a", 1], ["b", 2], ["c", 3], ["d", 4], ["e", 5]]);
map.partition(x, v => v % 2 == 1);
// [
//   Map(3) { "a" => 1, "c" => 3, "e" => 5 },
//   Map(2) { "b" => 2, "d" => 4 }
// ]
```

<br>
<br>


## References

- [Data.List.partition: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:partition)

[partition]: https://github.com/nodef/extra-map/wiki/partition
[partitionAs]: https://github.com/nodef/extra-map/wiki/partitionAs
