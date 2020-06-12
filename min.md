Finds smallest entry. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [min], [max], [range].

```javascript
object.min(x, [fc], [fm]);
// x:  an object
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: -3, d: -4};
object.min(x);
// [ 'd', -4 ]

object.min(x, (a, b) => Math.abs(a) - Math.abs(b));
// [ 'a', 1 ]

object.min(x, null, v => Math.abs(v));
// [ 'a', 1 ]
```

### references

- [Math.min: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/min)
- [Array.min: sugarjs](https://sugarjs.com/docs/#/Array/min)

[:running:]: https://npm.runkit.com/@extra-object/min
[:package:]: https://www.npmjs.com/package/@extra-object/min
[:moon:]: https://www.npmjs.com/package/@extra-object/min.min
[:ledger:]: https://unpkg.com/@extra-object/min/
[min]: https://github.com/nodef/extra-object/wiki/min
[max]: https://github.com/nodef/extra-object/wiki/max
[range]: https://github.com/nodef/extra-object/wiki/range
[:vhs:]: https://asciinema.org/a/338756
