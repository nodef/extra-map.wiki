Reduce all values to one value. [:running:] [:vhs:] [:package:] [:moon:]

```javascript
map.reduce(x, fn, [acc]);
// x:   a map
// fn:  reduce function (acc, v, k, x)
// acc: initial value
```

```javascript
const map = require('extra-map');

var x = new Map([['A', 1], ['B', 2], ['C', 3]]);
map.reduce(x, (acc, v) => acc + v);
// 6

map.reduce(x, (acc, v, k) => acc + k, 'keys=');
// 'keys=ABC'
```

[:running:]: https://npm.runkit.com/@extra-map/reduce
[:vhs:]: https://asciinema.org/a/ZnMWFVhihk3sRnxmltquYRcZW
[:package:]: https://www.npmjs.com/package/@extra-map/reduce
[:moon:]: https://www.npmjs.com/package/@extra-map/reduce.min
