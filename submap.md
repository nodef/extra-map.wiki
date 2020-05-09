Gives an arbitrary submap. [:running:] [:vhs:] [:package:] [:moon:]

```javascript
map.submap(x, [n], [r]);
// x: a map
// n: number of entries (-1 => any)
// r: random seed 0->1
```

```javascript
const map = require('extra-map');

var x = new Map([['A', 1], ['B', 2], ['C', 3]]);
map.submap(x);
// Map(1) { 'A' => 1 }

map.submap(x, 2);
// Map(2) { 'C' => 3, 'B' => 2 }

map.submap(x, 2, 0.1);
// Map(2) { 'A' => 1, 'B' => 2 }
```

[:running:]: https://npm.runkit.com/@extra-map/submap
[:vhs:]: https://asciinema.org/a/HsXQLgMhQaZPP4GjcU9BGrt6y
[:package:]: https://www.npmjs.com/package/@extra-map/submap
[:moon:]: https://www.npmjs.com/package/@extra-map/submap.min
