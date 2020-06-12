Gets value at key. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [get], [set], [remove].

```javascript
object.get(x, k);
// x: an object
// k: key
```

```javascript
const object = require('extra-object');

var x = {a: 2, b: 4, c: 6, d: 8};
object.get(x, 'b');
// 4

object.get(x, 'd');
// 8
```

### references

- [ArrayList.get: Java](https://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html#get(int))
- [_.nth: lodash](https://lodash.com/docs/4.17.15#nth)
- [Array.at: sugarjs](https://sugarjs.com/docs/#/Array/at)

[:running:]: https://npm.runkit.com/@extra-object/get
[:package:]: https://www.npmjs.com/package/@extra-object/get
[:moon:]: https://www.npmjs.com/package/@extra-object/get.min
[:ledger:]: https://unpkg.com/@extra-object/get/
[get]: https://github.com/nodef/extra-object/wiki/get
[set]: https://github.com/nodef/extra-object/wiki/set
[remove]: https://github.com/nodef/extra-object/wiki/remove
[:vhs:]: https://asciinema.org/a/338735
