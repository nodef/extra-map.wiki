Checks if value is map. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

<br>

```javascript
map.is(v);
// v: value
```

```javascript
const map = require("extra-map");

map.is(new Map([["a", 1], ["b", 2]]));
// true

map.is(new Map());
// true

map.is(1);
// false
```

<br>
<br>


## References

- [Array.isArray: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/isArray)
- [Array.isArray: sugarjs](https://sugarjs.com/docs/#/ES5/Array/isArray)

[:running:]: https://npm.runkit.com/@extra-map/is
[:package:]: https://www.npmjs.com/package/@extra-map/is
[:moon:]: https://www.npmjs.com/package/@extra-map/is.min
[:ledger:]: https://unpkg.com/@extra-map/is/
[:vhs:]: https://asciinema.org/a/339019
