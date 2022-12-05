Check if map has a key.

> Similar: [has], [hasValue], [hasEntry], [hasSubset], [hasPath].<br>
> Similar: [randomKey], [keys], [has].

<br>

```javascript
function has(x, k)
// x: a map
// k: search key
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2], ['c', -3]]);
map.has(x, 'd');
// → false

map.has(x, 'c');
// → true
```

<br>
<br>


## References

- [Array.prototype.includes: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes)
- [array-tools.contains: @75lb](https://www.npmjs.com/package/array-tools)


[has]: https://github.com/nodef/extra-map/wiki/has
[hasValue]: https://github.com/nodef/extra-map/wiki/hasValue
[hasEntry]: https://github.com/nodef/extra-map/wiki/hasEntry
[hasSubset]: https://github.com/nodef/extra-map/wiki/hasSubset
[hasPath]: https://github.com/nodef/extra-map/wiki/hasPath
[randomKey]: https://github.com/nodef/extra-map/wiki/randomKey
[keys]: https://github.com/nodef/extra-map/wiki/keys
