Creates object from lists. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [fromEntries], [fromLists].

```javascript
object.fromLists(ls);
// ls: lists, i.e. [keys, values]
```

```javascript
const object = require('extra-object');

var ls = [['a', 'b', 'c'], [1, 2, 3]];
object.fromLists(ls);
// { a: 1, b: 2, c: 3 }
```

### references

- [Array.prototype.entries: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/entries)

[:running:]: https://npm.runkit.com/@extra-object/from-lists
[:package:]: https://www.npmjs.com/package/@extra-object/from-lists
[:moon:]: https://www.npmjs.com/package/@extra-object/from-lists.min
[:ledger:]: https://unpkg.com/@extra-object/from-lists/
[fromEntries]: https://github.com/nodef/extra-object/wiki/fromEntries
[fromLists]: https://github.com/nodef/extra-object/wiki/fromLists
[:vhs:]: https://asciinema.org/a/338734
