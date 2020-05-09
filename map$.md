Updates values based on map function. [:running:] [:vhs:] [:package:] [:moon:]

```javascript
map.map$(x, fn, [ths]);
// x:   a map (updated)
// fn:  map function (v, k, x)
// ths: this argument
// --> x
```

```javascript
const map = require('extra-map');

var x = new Map([['A', 1], ['B', 2], ['C', -3]]);
map.map$(x, v => v * 2);
// Map(3) { 'A' => 2, 'B' => 4, 'C' => -6 }

x;
// Map(3) { 'A' => 2, 'B' => 4, 'C' => -6 }
```

[:running:]: https://npm.runkit.com/@extra-map/map-update
[:vhs:]: https://asciinema.org/a/cZN9j7eumCZSRqTc2E5T9LG9c
[:package:]: https://www.npmjs.com/package/@extra-map/map-update
[:moon:]: https://www.npmjs.com/package/@extra-map/map-update.min
