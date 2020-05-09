Segregates map keeping similar values together. [:running:] [:vhs:] [:package:] [:moon:]

```javascript
map.partition(x, fn, [ths]);
// x:   a map
// fn:  test function (v, k, x)
// ths: this argument
// --> [satisfies, doesnt]
```

```javascript
const map = require('extra-map');

var x = new Map([['A', 1], ['B', 2], ['C', 3]]);
map.partition(x, v => v % 2 === 0);
// [ Map(1) { 'B' => 2 }, Map(2) { 'A' => 1, 'C' => 3 } ]
```

[:running:]: https://npm.runkit.com/@extra-map/partition
[:vhs:]: https://asciinema.org/a/QXtd0fLzme6Pz2vN2ranLzVkg
[:package:]: https://www.npmjs.com/package/@extra-map/partition
[:moon:]: https://www.npmjs.com/package/@extra-map/partition.min
