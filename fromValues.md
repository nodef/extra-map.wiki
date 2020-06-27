Creates map from lists. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [from], [from$], [fromLists], [fromValues].

```javascript
map.fromLists(ls);
// ls: lists, i.e. [keys, values]
```

```javascript
const map = require('extra-map');

var vs = [1, 2, 3, 4];
map.fromValues(vs);
// Map(4) { 1 => 1, 2 => 2, 3 => 3, 4 => 4 }

map.fromValues(vs, v => v % 2);
// Map(2) { 1 => 3, 0 => 4 }
```

### references

- [Array.prototype.from: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/from)

