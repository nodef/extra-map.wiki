Exchanges two values. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [swap], [swap$].

```javascript
object.swap$(x, k, l);
// x: an object (updated)
// k: a key
// l: another key
// --> x
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: 3, d: 4};
object.swap$(x, 'a', 'b');
// { a: 2, b: 1, c: 3, d: 4 }

x;
// { a: 2, b: 1, c: 3, d: 4 }

var x = {a: 1, b: 2, c: 3, d: 4};
object.swap$(x, 'a', 'd');
// { a: 4, b: 2, c: 3, d: 1 }
```

### references

- [List-Extra.swapAt: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#swapAt)
- [Collections.swap: Java](https://docs.oracle.com/javase/7/docs/api/java/util/Collections.html#swap(java.util.List,%20int,%20int))
- [pure-swap: @alferov](https://www.npmjs.com/package/pure-swap)

[:running:]: https://npm.runkit.com/@extra-object/swap-update
[:package:]: https://www.npmjs.com/package/@extra-object/swap-update
[:moon:]: https://www.npmjs.com/package/@extra-object/swap-update.min
[:ledger:]: https://unpkg.com/@extra-object/swap-update/
[swap]: https://github.com/nodef/extra-object/wiki/swap
[swap$]: https://github.com/nodef/extra-object/wiki/swap$
[:vhs:]: https://asciinema.org/a/338781
