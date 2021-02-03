Finds largest entry. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [min], [max], [range].

<br>

```javascript
map.max(x, [fc], [fm]);
// x:  a map
// fc: compare function (a, b)
// fm: map function (v, k, x)
// --> [key, value]
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 1], ["b", 2], ["c", -3], ["d", -4]]);
map.max(x);
// [ "b", 2 ]

map.max(x, (a, b) => Math.abs(a) - Math.abs(b));
// [ "d", -4 ]

map.max(x, null, v => Math.abs(v));
// [ "d", -4 ]
```

<br>
<br>


## References

- [Math.max: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/max)
- [Array.max: sugarjs](https://sugarjs.com/docs/#/Array/max)

[:running:]: https://npm.runkit.com/@extra-map/max
[:package:]: https://www.npmjs.com/package/@extra-map/max
[:moon:]: https://www.npmjs.com/package/@extra-map/max.min
[:ledger:]: https://unpkg.com/@extra-map/max/
[min]: https://github.com/nodef/extra-map/wiki/min
[max]: https://github.com/nodef/extra-map/wiki/max
[range]: https://github.com/nodef/extra-map/wiki/range
[:vhs:]: https://asciinema.org/a/339033
