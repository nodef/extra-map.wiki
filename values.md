List all values.

> Similar: [randomValue], [hasValue], [values].<br>
> Similar: [keys], [values], [entries].

<br>

```javascript
function values(x)
// x: a map
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2], ['c', 3]]);
[...map.values(x)];
// → [ 1, 2, 3 ]
```

<br>
<br>


## References

- [Array.prototype.values: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/values)


[randomValue]: https://github.com/nodef/extra-map/wiki/value
[values]: https://github.com/nodef/extra-map/wiki/values
[hasValue]: https://github.com/nodef/extra-map/wiki/hasValue
[keys]: https://github.com/nodef/extra-map/wiki/keys
[entries]: https://github.com/nodef/extra-map/wiki/entries
