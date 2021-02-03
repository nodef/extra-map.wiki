Segregates values by similarity.
[:package:](https://www.npmjs.com/package/@extra-map/partition-as)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-map)
[:running:](https://npm.runkit.com/@extra-map/partition-as)
[:vhs:](https://asciinema.org/a/339036)
[:moon:](https://www.npmjs.com/package/@extra-map/partition-as.min)
[:scroll:](https://unpkg.com/@extra-map/partition-as/)
[:newspaper:](https://nodef.github.io/extra-map/)
[:blue_book:](https://github.com/nodef/extra-map/wiki/)

> Alternatives: [partition], [partitionAs].

<br>

```javascript
map.partitionAs(x, fm);
// x:  a map
// fm: map function (v, k, x)
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 1], ["b", 2], ["c", 3], ["d", 4]]);
map.partitionAs(x, v => v % 2 == 0);
// Map(2) {
//   false => Map(2) { "a" => 1, "c" => 3 },
//   true => Map(2) { "b" => 2, "d" => 4 }
// }

var x = new Map([["a", 1], ["b", 2], ["c", 3], ["d", 4], ["e", 5]]);
map.partitionAs(x, v => v % 3);
// Map(3) {
//   1 => Map(2) { "a" => 1, "d" => 4 },
//   2 => Map(2) { "b" => 2, "e" => 5 },
//   0 => Map(1) { "c" => 3 }
// }
```

<br>
<br>


## References

- [Data.List.partition: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:partition)

[partition]: https://github.com/nodef/extra-map/wiki/partition
[partitionAs]: https://github.com/nodef/extra-map/wiki/partitionAs
