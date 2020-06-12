Combines entries from objects, preferring last. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [concat], [concat$].

```javascript
object.concat$(x, ...ys);
// x:  an object (updated)
// ys: other objects
// --> x
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2};
var y = {c: 3, d: 4};
object.concat$(x, y);
// { a: 1, b: 2, c: 3, d: 4 }

x;
// { a: 1, b: 2, c: 3, d: 4 }

var x = {a: 1, b: 2};
var z = {d: 40, e: 50};
object.concat$(x, y, z);
// { a: 1, b: 2, c: 3, d: 40, e: 50 }
```

### references

- [Array.prototype.concat: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/concat)
- [Array.add: sugarjs](https://sugarjs.com/docs/#/Array/add)

[:running:]: https://npm.runkit.com/@extra-object/concat-update
[:package:]: https://www.npmjs.com/package/@extra-object/concat-update
[:moon:]: https://www.npmjs.com/package/@extra-object/concat-update.min
[:ledger:]: https://unpkg.com/@extra-object/concat-update/
[concat]: https://github.com/nodef/extra-object/wiki/concat
[concat$]: https://github.com/nodef/extra-object/wiki/concat$
[:vhs:]: https://asciinema.org/a/338715
