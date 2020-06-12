Picks an arbitrary key. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [key], [keys], [isKey].

```javascript
object.key(x, [r]);
// x: an object
// r: random seed 0->1
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: 3};
object.key(x);
// 'c'

object.key(x, 0.5);
// 'b'
```

### references

- [Array.sample: sugarjs](https://sugarjs.com/docs/#/Array/sample)

[:running:]: https://npm.runkit.com/@extra-object/key
[:package:]: https://www.npmjs.com/package/@extra-object/key
[:moon:]: https://www.npmjs.com/package/@extra-object/key.min
[:ledger:]: https://unpkg.com/@extra-object/key/
[key]: https://github.com/nodef/extra-object/wiki/key
[keys]: https://github.com/nodef/extra-object/wiki/keys
[isKey]: https://github.com/nodef/extra-object/wiki/isKey
[:vhs:]: https://asciinema.org/a/338750
