Removes first entry. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [shift], [shift$].

```javascript
object.shift(x);
// x: an object
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: 3};
object.shift(x);
// { b: 2, c: 3 }

var x = {a: 1, b: 2, c: 3, d: 4};
object.shift(x);
// { b: 2, c: 3, d: 4 }
```

### references

- [Array.prototype.shift: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/shift)
- [immutable-iterable-prototype: @azu](https://github.com/azu/immutable-iterable-prototype)

[:running:]: https://npm.runkit.com/@extra-map/shift
[:package:]: https://www.npmjs.com/package/@extra-map/shift
[:moon:]: https://www.npmjs.com/package/@extra-map/shift.min
[:ledger:]: https://unpkg.com/@extra-map/shift/
[shift]: https://github.com/nodef/extra-map/wiki/shift
[shift$]: https://github.com/nodef/extra-map/wiki/shift$
[:vhs:]: https://asciinema.org/a/338776
