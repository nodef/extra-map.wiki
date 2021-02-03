Checks if map has a value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [has], [hasValue], [hasEntry], [hasSubset], [hasPath].<br>
> Similar: [value], [values], [hasValue].

<br>

```javascript
map.hasValue(x, v, [fc], [fm]);
// x:  a map
// v:  value?
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 1], ["b", 2], ["c", -3]]);
map.hasValue(x, 3);
// false

map.hasValue(x, 3, (a, b) => Math.abs(a) - Math.abs(b));
// true

map.hasValue(x, 3, null, v => Math.abs(v));
// true
```

<br>
<br>


## References

- [Array.prototype.includes: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes)
- [array-tools.contains: @75lb](https://www.npmjs.com/package/array-tools)

[has]: https://github.com/nodef/extra-map/wiki/has
[hasValue]: https://github.com/nodef/extra-map/wiki/hasValue
[hasEntry]: https://github.com/nodef/extra-map/wiki/hasEntry
[hasSubset]: https://github.com/nodef/extra-map/wiki/hasSubset
[hasPath]: https://github.com/nodef/extra-map/wiki/hasPath
[value]: https://github.com/nodef/extra-map/wiki/value
[values]: https://github.com/nodef/extra-map/wiki/values
[:running:]: https://npm.runkit.com/@extra-map/has-value
[:vhs:]: https://asciinema.org/a/343627
[:package:]: https://www.npmjs.com/package/@extra-map/has-value
[:moon:]: https://www.npmjs.com/package/@extra-map/has-value.min
[:ledger:]: https://unpkg.com/@extra-map/has-value/
