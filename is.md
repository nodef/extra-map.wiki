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

[:running:]: https://npm.runkit.com/@extra-map/is
[:package:]: https://www.npmjs.com/package/@extra-map/is
[:moon:]: https://www.npmjs.com/package/@extra-map/is.min
[:ledger:]: https://unpkg.com/@extra-map/is/
[:vhs:]: https://asciinema.org/a/338741
