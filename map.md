Updates values based on map function. [:running:] [:vhs:] [:package:] [:moon:]

```javascript
map.map(x, fn, [ths]);
// x:   a map
// fn:  map function (v, k, x)
// ths: this argument
```

```javascript
const map = require('extra-map');

var x = new Map([['A', 1], ['B', 2], ['C', -3]]);
map.map$(x, v => v * 2);
// Map(3) { 'A' => 2, 'B' => 4, 'C' => -6 }
```

[:running:]: https://npm.runkit.com/@extra-map/map
[:vhs:]: https://asciinema.org/a/60XUPUoWwVHXYqutzZrgAlXCT
[:package:]: https://www.npmjs.com/package/@extra-map/map
[:moon:]: https://www.npmjs.com/package/@extra-map/map.min
