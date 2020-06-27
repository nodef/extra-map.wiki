Checks if map has a key. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [has], [hasValue], [hasEntry], [hasSubset], [hasPath].<br>
> Similar: [key], [keys], [has].

```javascript
map.isKey(x, k);
// x: a map
// k: key?
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2], ['c', -3]]);
map.has(x, 'd');
// false

map.has(x, 'c');
// true
```

### references

- [Array.prototype.includes: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes)
- [array-tools.contains: @75lb](https://www.npmjs.com/package/array-tools)

