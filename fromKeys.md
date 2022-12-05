Create a map from keys.

> Similar: [from], [fromLists], [fromKeys], [fromValues].

<br>

```javascript
function fromKeys(x, fm)
// x:  keys
// fm: map function for values (v, i, x)
```

<br>

```javascript
const {fromKeys} = require('extra-map');

var ks = ['a', 'b', 'c'];
map.fromKeys(ks);
// → Map(3) { 'a' => 'a', 'b' => 'b', 'c' => 'c' }

map.fromKeys(ks, k => k.charCodeAt(0) - 97 + 1);
// → Map(3) { 'a' => 1, 'b' => 2, 'c' => 3 }
```

<br>
<br>


[fromKeys]: https://github.com/nodef/extra-map/wiki/fromKeys
[from]: https://github.com/nodef/extra-map/wiki/from
[fromLists]: https://github.com/nodef/extra-map/wiki/fromLists
[fromValues]: https://github.com/nodef/extra-map/wiki/fromValues
