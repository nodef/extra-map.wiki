Convert entries to map.

> Alternatives: [from], [from$].<br>
> Similar: [from], [fromLists], [fromKeys], [fromValues].

<br>

```javascript
function from(x)
// x: entries
```

```javascript
const map = require('extra-map');

var es = [['a', 1], ['b', 2], ['c', 3]];
map.from(es);
// → Map(3) { 'a' => 1, 'b' => 2, 'c' => 3 }
```

<br>
<br>


## References

- [Array.prototype.from: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/from)


[from]: https://github.com/nodef/extra-map/wiki/from
[fromLists]: https://github.com/nodef/extra-map/wiki/fromLists
[from$]: https://github.com/nodef/extra-map/wiki/from$
[fromValues]: https://github.com/nodef/extra-map/wiki/fromValues
[fromKeys]: https://github.com/nodef/extra-map/wiki/fromKeys
