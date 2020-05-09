Finds smallest entry. [:running:] [:vhs:] [:package:] [:moon:]

```javascript
map.minOn(x, [fn], [ths]);
// x:   a map
// fn:  map function (v, k, x)
// ths: this argument
```

```javascript
const map = require('extra-map');

var x = new Map([['A', 1], ['B', 2], ['C', -3]]);
map.minOn(x);
// [ 'C', -3 ]

map.minOn(x, v => Math.abs(v));
// [ 'A', 1 ]
```

[:running:]: https://npm.runkit.com/@extra-map/min-on
[:vhs:]: https://asciinema.org/a/osBiqPkiG3wJLetagrKdpQ7Pr
[:package:]: https://www.npmjs.com/package/@extra-map/min-on
[:moon:]: https://www.npmjs.com/package/@extra-map/min-on.min
