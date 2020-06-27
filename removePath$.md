Deletes an entry. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [remove], [remove$], [removePath$].<br>
> Similar: [get], [set], [remove].

```javascript
map.remove$(x, k);
// x: a map (updated)
// k: key
// --> x
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 2], ['b', 4], ['c', 6]]);
var y = new Map([['x', x], ['e', 10], ['f', 12]]);
map.removePath$(y, ['e']);
// Map(2) { 'x' => Map(3) { 'a' => 2, 'b' => 4, 'c' => 6 }, 'f' => 12 }

y;
// Map(2) { 'x' => Map(3) { 'a' => 2, 'b' => 4, 'c' => 6 }, 'f' => 12 }

map.removePath$(y, ['x', 'b']);
// Map(2) { 'x' => Map(2) { 'a' => 2, 'c' => 6 }, 'f' => 12 }

map.removePath$(y, ['x', 'b', 'c']);
// Map(2) { 'x' => Map(2) { 'a' => 2, 'c' => 6 }, 'f' => 12 } (no effect)
```

### references

- [List-Extra.updateAt: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#updateAt)
- [List.set: Java](https://docs.oracle.com/javase/7/docs/api/java/util/List.html#set(int,%20E))

