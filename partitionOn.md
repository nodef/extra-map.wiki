Segregates map keeping similar values together. [:running:] [:vhs:] [:package:] [:moon:]

```javascript
map.partitionOn(x, [fn], [ths]);
// x:   an array
// fn:  map function (v, k, x)
// ths: this argument
// --> Map {key => values}
```

```javascript
const map = require('extra-map');

var x = new Map([['A', 1], ['B', 2], ['C', 3]]);
map.partitionOn(x);
// Map(3) { 1 => [ 1 ], 2 => [ 2 ], 3 => [ 3 ] }

map.partitionOn(x, v => v % 2);
// Map(2) { 1 => [ 1, 3 ], 0 => [ 2 ] }
```

[:running:]: https://npm.runkit.com/@extra-map/partition-on
[:vhs:]: https://asciinema.org/a/c1qAN1wRM73JwtvkXkNBIOHgC
[:package:]: https://www.npmjs.com/package/@extra-map/partition-on
[:moon:]: https://www.npmjs.com/package/@extra-map/partition-on.min
