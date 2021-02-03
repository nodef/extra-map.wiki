Joins entries together. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

<br>

```javascript
map.join(x, [sep], [asc]);
// x:   a map
// sep: separator (,)
// asc: associator (=)
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 1], ["b", 2], ["c", 3]]);
map.join(x);
// "a=1,b=2,c=3"

map.join(x, ", ", " => ");
// "a => 1, b => 2, c => 3"
```

<br>
<br>


## References

- [Array.prototype.join: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/join)

[:running:]: https://npm.runkit.com/@extra-map/join
[:package:]: https://www.npmjs.com/package/@extra-map/join
[:moon:]: https://www.npmjs.com/package/@extra-map/join.min
[:ledger:]: https://unpkg.com/@extra-map/join/
[:vhs:]: https://asciinema.org/a/340126
