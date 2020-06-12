Checks if object has a key. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [key], [keys], [isKey].

```javascript
object.isKey(x, k);
// x: an object
// k: key?
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: -3};
object.isKey(x, 'd');
// false

object.isKey(x, 'c');
// true
```

### references

- [Array.prototype.includes: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes)
- [array-tools.contains: @75lb](https://www.npmjs.com/package/array-tools)

[:running:]: https://npm.runkit.com/@extra-object/is-key
[:package:]: https://www.npmjs.com/package/@extra-object/is-key
[:moon:]: https://www.npmjs.com/package/@extra-object/is-key.min
[:ledger:]: https://unpkg.com/@extra-object/is-key/
[key]: https://github.com/nodef/extra-object/wiki/key
[keys]: https://github.com/nodef/extra-object/wiki/keys
[isKey]: https://github.com/nodef/extra-object/wiki/isKey
[:vhs:]: https://asciinema.org/a/338747
