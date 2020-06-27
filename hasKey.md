Checks if map has a key. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [key], [keys], [isKey].

```javascript
map.isKey(x, k);
// x: a map
// k: key?
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2], ['c', -3]]);
map.hasKey(x, 'd');
// false

map.hasKey(x, 'c');
// true
```

### references

- [Array.prototype.includes: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes)
- [array-tools.contains: @75lb](https://www.npmjs.com/package/array-tools)

[:running:]: https://npm.runkit.com/@extra-map/is-key
[:package:]: https://www.npmjs.com/package/@extra-map/is-key
[:moon:]: https://www.npmjs.com/package/@extra-map/is-key.min
[:ledger:]: https://unpkg.com/@extra-map/is-key/
[key]: https://github.com/nodef/extra-map/wiki/key
[keys]: https://github.com/nodef/extra-map/wiki/keys
[isKey]: https://github.com/nodef/extra-map/wiki/isKey
[:vhs:]: https://asciinema.org/a/339024
