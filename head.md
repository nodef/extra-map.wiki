Gets first entry. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [head], [tail].

```javascript
object.head(x);
// x: an object
```

```javascript
const object = require('extra-object');

object.head({a: 1, b: 2, c: 3});
// [ 'a', 1 ]

object.head({});
// [ null, undefined ]
```

### references

- [Data.List.head: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:head)
- [_.head: lodash](https://lodash.com/docs/4.17.15#head)
- [Array.first: sugarjs](https://sugarjs.com/docs/#/Array/first)

[:running:]: https://npm.runkit.com/@extra-map/head
[:package:]: https://www.npmjs.com/package/@extra-map/head
[:moon:]: https://www.npmjs.com/package/@extra-map/head.min
[:ledger:]: https://unpkg.com/@extra-map/head/
[head]: https://github.com/nodef/extra-map/wiki/head
[tail]: https://github.com/nodef/extra-map/wiki/tail
[:vhs:]: https://asciinema.org/a/338736
