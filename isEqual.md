Checks if two objects are equal. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [compare], [isEqual].

```javascript
object.isEqual(x, y, [fc], [fm]);
// x:  an object
// y:  another object
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2]]);
var y = new Map([['a', 1], ['b', 2]]);
map.isEqual(x, y);
// true

var y = new Map([['a', 11], ['b', 12]]);
map.isEqual(x, y);
// false

map.isEqual(x, y, (a, b) => (a % 10) - (b % 10));
// true

map.isEqual(x, y, null, v => v % 10);
// true
```

### references

- [Array.isEqual: sugarjs](https://sugarjs.com/docs/#/Array/isEqual)
- [is-arrays-equal: @teaegg](https://www.npmjs.com/package/is-arrays-equal)
- [shallow-equal: @moroshko](https://www.npmjs.com/package/shallow-equal)

[:running:]: https://npm.runkit.com/@extra-map/is-equal
[:package:]: https://www.npmjs.com/package/@extra-map/is-equal
[:moon:]: https://www.npmjs.com/package/@extra-map/is-equal.min
[:ledger:]: https://unpkg.com/@extra-map/is-equal/
[compare]: https://github.com/nodef/extra-map/wiki/compare
[isEqual]: https://github.com/nodef/extra-map/wiki/isEqual
[:vhs:]: https://asciinema.org/a/338746
