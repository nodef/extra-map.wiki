Checks if map has a value. [:running:] [:vhs:] [:package:] [:moon:]

```javascript
map.isValueOn(x, v, [fn], [ths]);
// x:   a map
// v:   value?
// fn:  map function (v, k, x)
// ths: this argument
```

```javascript
const map = require('extra-map');

var x = new Map([['A', 1], ['B', 2], ['C', -3]]);
map.isValueOn(x, 3);
// false

map.isValueOn(x, 3, v => Math.abs(v));
// true
```

[:running:]: https://npm.runkit.com/@extra-map/is-value-on
[:vhs:]: https://asciinema.org/a/yfdmGaDb6xLJp5VFeYdPSbk2F
[:package:]: https://www.npmjs.com/package/@extra-map/is-value-on
[:moon:]: https://www.npmjs.com/package/@extra-map/is-value-on.min
