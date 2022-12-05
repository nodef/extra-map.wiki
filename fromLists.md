Convert lists to map.

> Similar: [from], [fromLists], [fromKeys], [fromValues].

<br>

```javascript
function fromLists(x)
// x: lists, i.e. [keys, values]
```

```javascript
const map = require('extra-map');

var ls = [['a', 'b', 'c'], [1, 2, 3]];
map.fromLists(ls);
// → Map(3) { 'a' => 1, 'b' => 2, 'c' => 3 }
```

<br>
<br>


## References

- [Array.prototype.from: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/from)


[from]: https://github.com/nodef/extra-map/wiki/from
[fromLists]: https://github.com/nodef/extra-map/wiki/fromLists
[fromValues]: https://github.com/nodef/extra-map/wiki/fromValues
[fromKeys]: https://github.com/nodef/extra-map/wiki/fromKeys
