Checks if value is object. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

```javascript
object.is(v);
// v: value
```

```javascript
const object = require('extra-object');

object.is({a: 1, b: 2});
// true

object.is({});
// true

object.is(1);
// false
```

### references

- [Array.isArray: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/isArray)
- [Array.isArray: sugarjs](https://sugarjs.com/docs/#/ES5/Array/isArray)

[:running:]: https://npm.runkit.com/@extra-object/is
[:package:]: https://www.npmjs.com/package/@extra-object/is
[:moon:]: https://www.npmjs.com/package/@extra-object/is.min
[:ledger:]: https://unpkg.com/@extra-object/is/
[:vhs:]: https://asciinema.org/a/338741
