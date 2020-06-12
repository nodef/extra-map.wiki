Removes first entry. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [shift], [shift$].

```javascript
object.shift$(x);
// x: an object (updated)
// --> x
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: 3};
object.shift$(x);
// { b: 2, c: 3 }

x;
// { b: 2, c: 3 }

object.shift$(x);
// { c: 3 }
```

### references

- [Array.prototype.shift: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/shift)
- [immutable-iterable-prototype: @azu](https://github.com/azu/immutable-iterable-prototype)

[:running:]: https://npm.runkit.com/@extra-object/shift-update
[:package:]: https://www.npmjs.com/package/@extra-object/shift-update
[:moon:]: https://www.npmjs.com/package/@extra-object/shift-update.min
[:ledger:]: https://unpkg.com/@extra-object/shift-update/
[shift]: https://github.com/nodef/extra-object/wiki/shift
[shift$]: https://github.com/nodef/extra-object/wiki/shift$
[:vhs:]: https://asciinema.org/a/338775
