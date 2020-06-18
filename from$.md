Creates map from entries. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [from], [from$], [fromLists].

```javascript
map.from(es);
// es: entries
```

```javascript
const map = require('extra-map');

var es = [['a', 1], ['b', 2], ['c', 3]];
map.from$(es);
// Map(3) { 'a' => 1, 'b' => 2, 'c' => 3 }

var x = new Map(es);
var a = map.from$(x);
// a === x (map is reused)

a.set('a', 10);
x;
// Map(3) { 'a' => 10, 'b' => 2, 'c' => 3 }
```

### references

- [Array.prototype.entries: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/entries)

[from]: https://github.com/nodef/extra-map/wiki/from
[fromLists]: https://github.com/nodef/extra-map/wiki/fromLists
[:vhs:]: https://asciinema.org/a/339012
