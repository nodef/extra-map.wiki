Gets value at path in a nested map. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [hasPath], [getPath], [setPath$], [removePath$].

```javascript
map.getPath(x, p);
// x: a nested map
// p: path
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 2], ['b', 4], ['c', 6]]);
var y = new Map([['x', x], ['e', 10], ['f', 12]]);
map.hasPath(y, ['e']);
// true

map.hasPath(y, ['x', 'b']);
// true

map.hasPath(y, ['x', 'b', 'c']);
// false
```

### references

- [ArrayList.get: Java](https://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html#get(int))
- [_.nth: lodash](https://lodash.com/docs/4.17.15#nth)
- [Array.at: sugarjs](https://sugarjs.com/docs/#/Array/at)

