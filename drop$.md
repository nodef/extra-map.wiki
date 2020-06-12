Removes first n entries. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [drop], [drop$].<br>
> Similar: [take], [drop].

```javascript
object.drop$(x, [n]);
// x: an object (updated)
// n: number of entries (1)
// --> x
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: 3, d: 4, e: 5};
object.drop$(x, 2);
// { c: 3, d: 4, e: 5 }

x;
// { c: 3, d: 4, e: 5 }

var x = {a: 1, b: 2, c: 3, d: 4, e: 5};
object.drop$(x, 3);
// { d: 4, e: 5 }
```

### references

- [Data.List.drop: Haskell](https://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html#v:drop)
- [Array.prototype.slice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)
- [_.drop: lodash](https://lodash.com/docs/4.17.15#drop)

[:running:]: https://npm.runkit.com/@extra-object/drop-update
[:package:]: https://www.npmjs.com/package/@extra-object/drop-update
[:moon:]: https://www.npmjs.com/package/@extra-object/drop-update.min
[:ledger:]: https://unpkg.com/@extra-object/drop-update/
[drop]: https://github.com/nodef/extra-object/wiki/drop
[drop$]: https://github.com/nodef/extra-object/wiki/drop$
[take]: https://github.com/nodef/extra-object/wiki/take
[:vhs:]: https://asciinema.org/a/338720
