Creates object from entries. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [fromEntries], [fromLists].

```javascript
object.fromEntries(es);
// es: entries
```

```javascript
const object = require('extra-object');

var es = [['a', 1], ['b', 2], ['c', 3]];
object.fromEntries(es);
// { a: 1, b: 2, c: 3 }
```

### references

- [Array.prototype.entries: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/entries)

[:running:]: https://npm.runkit.com/@extra-object/from-entries
[:package:]: https://www.npmjs.com/package/@extra-object/from-entries
[:moon:]: https://www.npmjs.com/package/@extra-object/from-entries.min
[:ledger:]: https://unpkg.com/@extra-object/from-entries/
[fromEntries]: https://github.com/nodef/extra-object/wiki/fromEntries
[fromLists]: https://github.com/nodef/extra-object/wiki/fromLists
[:vhs:]: https://asciinema.org/a/338733
