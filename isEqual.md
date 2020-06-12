Checks if two objects are equal. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [compare], [isEqual].

```javascript
object.isEqual(x, y, [fc], [fm]);
// x:  an object
// y:  another object
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2};
object.isEqual(x, {a: 1, b: 2});
// true

object.isEqual(x, {a: 11, b: 12});
// false

object.isEqual(x, {a: 11, b: 12}, (a, b) => (a % 10) - (b % 10));
// true

object.isEqual(x, {a: 11, b: 12}, null, v => v % 10);
// true
```

### references

- [Array.isEqual: sugarjs](https://sugarjs.com/docs/#/Array/isEqual)
- [is-arrays-equal: @teaegg](https://www.npmjs.com/package/is-arrays-equal)
- [shallow-equal: @moroshko](https://www.npmjs.com/package/shallow-equal)

[:running:]: https://npm.runkit.com/@extra-object/is-equal
[:package:]: https://www.npmjs.com/package/@extra-object/is-equal
[:moon:]: https://www.npmjs.com/package/@extra-object/is-equal.min
[:ledger:]: https://unpkg.com/@extra-object/is-equal/
[compare]: https://github.com/nodef/extra-object/wiki/compare
[isEqual]: https://github.com/nodef/extra-object/wiki/isEqual
[:vhs:]: https://asciinema.org/a/338746
