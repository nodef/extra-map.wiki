Picks an arbitrary subset.
[:package:](https://www.npmjs.com/package/@extra-map/subset)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-map)
[:running:](https://npm.runkit.com/@extra-map/subset)
[:vhs:](https://asciinema.org/a/341108)
[:moon:](https://www.npmjs.com/package/@extra-map/subset.min)
[:scroll:](https://unpkg.com/@extra-map/subset/)
[:newspaper:](https://nodef.github.io/extra-map/)
[:blue_book:](https://github.com/nodef/extra-map/wiki/)

> Similar: [subset], [subsets], [isSubset].

<br>

```javascript
map.subset(x, [n], [r]);
// x: a map
// n: number of entries (-1 => any)
// r: random seed 0->1
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 1], ["b", 2], ["c", 3], ["d", 4]]);
map.subset(x);
// Map(2) { "b" => 2, "c" => 3 }

map.subset(x, 3, 0.3);
// Map(3) { "a" => 1, "b" => 2, "d" => 4 }

map.subset(x, 2, 0.3);
// Map(2) { "b" => 2, "d" => 4 }
```

<br>
<br>


## References

- [shuffle: PHP](https://www.php.net/manual/en/function.shuffle.php)
- [shuffle-seed: @webcaetano](https://www.npmjs.com/package/shuffle-seed)
- [shuffle-array: @pazguille](https://www.npmjs.com/package/shuffle-array)
- [Seeding the random number generator in Javascript](https://stackoverflow.com/a/47593316/1413259)

[subset]: https://github.com/nodef/extra-map/wiki/subset
[subsets]: https://github.com/nodef/extra-map/wiki/subsets
[isSubset]: https://github.com/nodef/extra-map/wiki/isSubset
