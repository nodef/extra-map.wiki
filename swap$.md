Exchanges two values. [:running:] [:vhs:] [:package:] [:moon:]

```javascript
map.swap$(x, k, l);
// x: a map (updated)
// k: a key
// l: another key
// --> x
```

```javascript
const map = require('extra-map');

var x = new Map([['A', 1], ['B', 2], ['C', 3]]);
map.swap$(x, 'A', 'B');
// Map(3) { 'A' => 2, 'B' => 1, 'C' => 3 }

x;
// Map(3) { 'A' => 2, 'B' => 1, 'C' => 3 }

var x = new Map([['A', 1], ['B', 2], ['C', 3]]);
map.swap$(x, 'A', 'C');
// Map(3) { 'A' => 3, 'B' => 2, 'C' => 1 }
```

[:running:]: https://npm.runkit.com/@extra-map/swap-update
[:vhs:]: https://asciinema.org/a/hfo7iQmT65hRQeWVTLqqhuGkH
[:package:]: https://www.npmjs.com/package/@extra-map/swap-update
[:moon:]: https://www.npmjs.com/package/@extra-map/swap-update.min
