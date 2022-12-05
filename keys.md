List all keys.

> Similar: [randomKey], [keys], [has].<br>
> Similar: [keys], [values], [entries].

<br>

```javascript
function keys(x)
// x: a map
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2], ['c', 3]]);
[...map.keys(x)];
// → [ 'a', 'b', 'c' ]
```

<br>
<br>


## References

- [Array.prototype.values: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/values)


[randomKey]: https://github.com/nodef/extra-map/wiki/randomKey
[keys]: https://github.com/nodef/extra-map/wiki/keys
[has]: https://github.com/nodef/extra-map/wiki/has
[values]: https://github.com/nodef/extra-map/wiki/values
[entries]: https://github.com/nodef/extra-map/wiki/entries
