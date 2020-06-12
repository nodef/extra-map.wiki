Picks an arbitrary submap. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [subobject], [subobjects], [isSubobject].

```javascript
map.submap(x, [n], [r]);
// x: a map
// n: number of entries (-1 => any)
// r: random seed 0->1
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2], ['c', 3], ['d', 4]]);
map.submap(x);
// Map(2) { 'b' => 2, 'c' => 3 }

map.submap(x, 3, 0.3);
// Map(3) { 'a' => 1, 'b' => 2, 'd' => 4 }

map.submap(x, 2, 0.3);
// Map(2) { 'b' => 2, 'd' => 4 }
```

### references

- [shuffle: PHP](https://www.php.net/manual/en/function.shuffle.php)
- [shuffle-seed: @webcaetano](https://www.npmjs.com/package/shuffle-seed)
- [shuffle-array: @pazguille](https://www.npmjs.com/package/shuffle-array)
- [Seeding the random number generator in Javascript](https://stackoverflow.com/a/47593316/1413259)

[:running:]: https://npm.runkit.com/@extra-map/subobject
[:package:]: https://www.npmjs.com/package/@extra-map/subobject
[:moon:]: https://www.npmjs.com/package/@extra-map/subobject.min
[:ledger:]: https://unpkg.com/@extra-map/subobject/
[subobject]: https://github.com/nodef/extra-map/wiki/subobject
[subobjects]: https://github.com/nodef/extra-map/wiki/subobjects
[isSubobject]: https://github.com/nodef/extra-map/wiki/isSubobject
[:running:]: https://npm.runkit.com/@extra-map/submap
[:package:]: https://www.npmjs.com/package/@extra-map/submap
[:moon:]: https://www.npmjs.com/package/@extra-map/submap.min
[:ledger:]: https://unpkg.com/@extra-map/submap/
[:vhs:]: https://asciinema.org/a/339057
