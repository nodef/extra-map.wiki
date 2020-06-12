Flattens nested object, using map function. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [flat], [flatMap].

```javascript
object.flatMap(x, [fn], [ths]);
// x:   a nested object
// fn:  map function (v, k, x)
// ths: this argument
```

```javascript
const object = require('extra-object');

var x = {ab: {a: 1, b: 2}, cde: {c: 3, de: {d: 4, e: {e: 5}}}};
object.flatMap(x);
// { a: 1, b: 2, c: 3, de: { d: 4, e: { e: 5 } } }

object.flatMap(x, v => object.flat(v, 1));
// { a: 1, b: 2, c: 3, d: 4, e: { e: 5 } }

object.flatMap(x, v => object.flat(v));
// { a: 1, b: 2, c: 3, d: 4, e: 5 }
```

### references

- [Array.prototype.flat: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/flat)
- [_.flatten: lodash](https://lodash.com/docs/#flatten)
- [_.flattenDeep: lodash](https://lodash.com/docs/4.17.15#flattenDeep)
- [_.flattenDepth: lodash](https://lodash.com/docs/4.17.15#flattenDepth)
- [Array.flatten: sugarjs](https://sugarjs.com/docs/#/Array/flatten)

[:running:]: https://npm.runkit.com/@extra-object/flat-map
[:package:]: https://www.npmjs.com/package/@extra-object/flat-map
[:moon:]: https://www.npmjs.com/package/@extra-object/flat-map.min
[:ledger:]: https://unpkg.com/@extra-object/flat-map/
[flat]: https://github.com/nodef/extra-object/wiki/flat
[flatMap]: https://github.com/nodef/extra-object/wiki/flatMap
[:vhs:]: https://asciinema.org/a/338732
