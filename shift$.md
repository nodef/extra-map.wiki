Removes first value. [:running:] [:vhs:] [:package:] [:moon:]

```javascript
map.shift$(x);
// x: a map (updated)
// --> [key, value]
```

```javascript
const map = require('extra-map');

var x = new Map([['A', 1], ['B', 2], ['C', 3]]);
map.shift$(x);
// [ 'A', 1 ]

x;
// Map(2) { 'B' => 2, 'C' => 3 }

map.shift$(x);
// [ 'B', 2 ]

x;
// Map(1) { 'C' => 3 }
```

[:running:]: https://npm.runkit.com/@extra-map/shift-update
[:vhs:]: https://asciinema.org/a/D2T2m1eIzIpRDDeizH5NOYZFn
[:package:]: https://www.npmjs.com/package/@extra-map/shift-update
[:moon:]: https://www.npmjs.com/package/@extra-map/shift-update.min
