Lists all possible subsets.
[:package:](https://www.npmjs.com/package/@extra-map/subsets)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-map)
[:running:](https://npm.runkit.com/@extra-map/subsets)
[:vhs:](https://asciinema.org/a/341109)
[:moon:](https://www.npmjs.com/package/@extra-map/subsets.min)
[:scroll:](https://unpkg.com/@extra-map/subsets/)
[:newspaper:](https://nodef.github.io/extra-map/)
[:blue_book:](https://github.com/nodef/extra-map/wiki/)

> Similar: [subset], [subsets], [isSubset].

<br>

```javascript
map.subsets(x, [n]);
// x: a map
// n: number of entries (-1 => any)
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 1], ["b", 2]]);
[...map.subsets(x)];
// [
//   Map(0) {},
//   Map(1) { "a" => 1 },
//   Map(1) { "b" => 2 },
//   Map(2) { "a" => 1, "b" => 2 }
// ]

var x = new Map([["a", 1], ["b", 2], ["c", 3]]);
[...map.subsets(x)];
// [
//   Map(0) {},
//   Map(1) { "a" => 1 },
//   Map(1) { "b" => 2 },
//   Map(2) { "a" => 1, "b" => 2 },
//   Map(1) { "c" => 3 },
//   Map(2) { "a" => 1, "c" => 3 },
//   Map(2) { "b" => 2, "c" => 3 },
//   Map(3) { "a" => 1, "b" => 2, "c" => 3 }
// ]
```

<br>
<br>


## References

- [Data.List.subsequences: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:subsequences)

[subset]: https://github.com/nodef/extra-map/wiki/subset
[subsets]: https://github.com/nodef/extra-map/wiki/subsets
[isSubset]: https://github.com/nodef/extra-map/wiki/isSubset
