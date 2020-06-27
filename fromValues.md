Creates map from lists. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [from], [fromLists].

```javascript
map.fromLists(ls);
// ls: lists, i.e. [keys, values]
```

```javascript
const map = require('extra-map');

var vs = [1, 2, 3, 4];
map.fromValues(vs);
// Map(4) { 1 => 1, 2 => 2, 3 => 3, 4 => 4 }

map.fromValues(vs, v => v % 2);
// Map(2) { 1 => 3, 0 => 4 }
```

### references

- [Array.prototype.entries: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/entries)

[:running:]: https://npm.runkit.com/@extra-map/from-lists
[:package:]: https://www.npmjs.com/package/@extra-map/from-lists
[:moon:]: https://www.npmjs.com/package/@extra-map/from-lists.min
[:ledger:]: https://unpkg.com/@extra-map/from-lists/
[from]: https://github.com/nodef/extra-map/wiki/from
[fromLists]: https://github.com/nodef/extra-map/wiki/fromLists
[:vhs:]: https://asciinema.org/a/339013
