Combines entries from objects, preferring last. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [concat], [concat$].

```javascript
object.concat$(x, ...ys);
// x:  an object (updated)
// ys: other objects
// --> x
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2]]);
var y = new Map([['c', 3], ['d', 4]]);
map.concat$(x, y);
// Map(4) { 'a' => 1, 'b' => 2, 'c' => 3, 'd' => 4 }

x;
// Map(4) { 'a' => 1, 'b' => 2, 'c' => 3, 'd' => 4 }

var x = new Map([['a', 1], ['b', 2]]);
var z = new Map([['d', 40], ['e', 50]]);
map.concat$(x, y, z);
// Map(5) { 'a' => 1, 'b' => 2, 'c' => 3, 'd' => 40, 'e' => 50 }
```

### references

- [Array.prototype.concat: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/concat)
- [Array.add: sugarjs](https://sugarjs.com/docs/#/Array/add)

[:running:]: https://npm.runkit.com/@extra-map/concat-update
[:package:]: https://www.npmjs.com/package/@extra-map/concat-update
[:moon:]: https://www.npmjs.com/package/@extra-map/concat-update.min
[:ledger:]: https://unpkg.com/@extra-map/concat-update/
[concat]: https://github.com/nodef/extra-map/wiki/concat
[concat$]: https://github.com/nodef/extra-map/wiki/concat$
[:vhs:]: https://asciinema.org/a/338715
