Checks if object has a value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [value], [values], [isValue].

```javascript
object.isValue(x, v, [fc], [fm]);
// x:  an object
// v:  value?
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2], ['c', -3]]);
map.isValue(x, 3);
// false

map.isValue(x, 3, (a, b) => Math.abs(a) - Math.abs(b));
// true

map.isValue(x, 3, null, v => Math.abs(v));
// true
```

### references

- [Array.prototype.includes: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes)
- [array-tools.contains: @75lb](https://www.npmjs.com/package/array-tools)

[:running:]: https://npm.runkit.com/@extra-map/is-value
[:package:]: https://www.npmjs.com/package/@extra-map/is-value
[:moon:]: https://www.npmjs.com/package/@extra-map/is-value.min
[:ledger:]: https://unpkg.com/@extra-map/is-value/
[value]: https://github.com/nodef/extra-map/wiki/value
[values]: https://github.com/nodef/extra-map/wiki/values
[isValue]: https://github.com/nodef/extra-map/wiki/isValue
[:vhs:]: https://asciinema.org/a/338749
