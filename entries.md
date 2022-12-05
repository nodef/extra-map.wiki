List all key-value pairs.

> Similar: [randomEntry], [entries], [hasEntry].<br>
> Similar: [keys], [values], [entries].

<br>

```javascript
function entries(x)
// x: a map
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2], ['c', 3]]);
[...map.entries(x)];
// → [ [ 'a', 1 ], [ 'b', 2 ], [ 'c', 3 ] ]
```

<br>
<br>


## References

- [Array.prototype.entries: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/entries)


[keys]: https://github.com/nodef/extra-map/wiki/keys
[values]: https://github.com/nodef/extra-map/wiki/values
[entries]: https://github.com/nodef/extra-map/wiki/entries
[randomEntry]: https://github.com/nodef/extra-map/wiki/randomEntry
[hasEntry]: https://github.com/nodef/extra-map/wiki/hasEntry
