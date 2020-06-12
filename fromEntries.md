Creates object from entries. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [fromEntries], [fromLists].

```javascript
object.fromEntries(es);
// es: entries
```

```javascript
const map = require('extra-map');

var es = [['a', 1], ['b', 2], ['c', 3]];
map.fromEntries(es);
// Map(3) { 'a' => 1, 'b' => 2, 'c' => 3 }
```

### references

- [Array.prototype.entries: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/entries)

[:running:]: https://npm.runkit.com/@extra-map/from-entries
[:package:]: https://www.npmjs.com/package/@extra-map/from-entries
[:moon:]: https://www.npmjs.com/package/@extra-map/from-entries.min
[:ledger:]: https://unpkg.com/@extra-map/from-entries/
[fromEntries]: https://github.com/nodef/extra-map/wiki/fromEntries
[fromLists]: https://github.com/nodef/extra-map/wiki/fromLists
[:vhs:]: https://asciinema.org/a/338733
