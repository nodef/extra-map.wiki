Checks if map has a value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [has], [hasValue], [hasEntry], [hasSubset], [hasPath].<br>
> Similar: [value], [values], [hasValue].

```javascript
map.isValue(x, v, [fc], [fm]);
// x:  a map
// v:  value?
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2], ['c', -3]]);
map.hasValue(x, 3);
// false

map.hasValue(x, 3, (a, b) => Math.abs(a) - Math.abs(b));
// true

map.hasValue(x, 3, null, v => Math.abs(v));
// true
```

### references

- [Array.prototype.includes: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes)
- [array-tools.contains: @75lb](https://www.npmjs.com/package/array-tools)

