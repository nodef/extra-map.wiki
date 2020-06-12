Gets object without the first entry. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [head], [tail].

```javascript
object.tail(x);
// x: an object
```

```javascript
const object = require('extra-object');

object.tail({a: 1, b: 2, c: 3});
// { b: 2, c: 3 }

object.tail({a: 1});
// {}
```

### references

- [Data.List.tail: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:tail)
- [_.tail: lodash](https://lodash.com/docs/4.17.15#tail)

[:running:]: https://npm.runkit.com/@extra-object/tail
[:package:]: https://www.npmjs.com/package/@extra-object/tail
[:moon:]: https://www.npmjs.com/package/@extra-object/tail.min
[:ledger:]: https://unpkg.com/@extra-object/tail/
[head]: https://github.com/nodef/extra-object/wiki/head
[tail]: https://github.com/nodef/extra-object/wiki/tail
[:vhs:]: https://asciinema.org/a/338784
