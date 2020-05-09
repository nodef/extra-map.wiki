Finds largest entry. [:running:] [:vhs:] [:package:] [:moon:]

```javascript
map.maxOn(x, [fn], [ths]);
// x:   a map
// fn:  map function (v, k, x)
// ths: this argument
```

```javascript
const map = require('extra-map');

var x = new Map([['A', 1], ['B', 2], ['C', -3]]);
map.maxOn(x);
// [ 'B', 2 ]

map.maxOn(x, v => Math.abs(v));
// [ 'C', -3 ]
```

[:running:]: https://npm.runkit.com/@extra-map/max-on
[:vhs:]: https://asciinema.org/a/IhWhyhlyAZwG9Dqr3QjMeYa4s
[:package:]: https://www.npmjs.com/package/@extra-map/max-on
[:moon:]: https://www.npmjs.com/package/@extra-map/max-on.min
