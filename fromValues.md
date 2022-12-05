Create a map from values.

> Similar: [from], [fromLists], [fromKeys], [fromValues].

<br>

```javascript
function fromValues(x, fm)
// x:  values
// fm: map function for keys (v, i, x)
```

```javascript
const map = require('extra-map');

var vs = [1, 2, 3, 4];
map.fromValues(vs);
// → Map(4) { 1 => 1, 2 => 2, 3 => 3, 4 => 4 }

map.fromValues(vs, v => v % 2);
// → Map(2) { 1 => 3, 0 => 4 }
```

<br>
<br>


## References

- [Array.prototype.from: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/from)


[from]: https://github.com/nodef/extra-map/wiki/from
[fromLists]: https://github.com/nodef/extra-map/wiki/fromLists
[fromValues]: https://github.com/nodef/extra-map/wiki/fromValues
[fromKeys]: https://github.com/nodef/extra-map/wiki/fromKeys
