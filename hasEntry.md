Check if map has an entry.

> Similar: [has], [hasValue], [hasEntry], [hasSubset], [hasPath].<br>
> Similar: [randomEntry], [entries], [hasEntry].

<br>

```javascript
function hasEntry(x, e, fc, fm)
// x:  a map
// e:  search entry ([k, v])
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2], ['c', -3]]);
map.hasEntry(x, ['c', 3]);
// → false

map.hasEntry(x, ['c', 3], (a, b) => Math.abs(a) - Math.abs(b));
// → true

map.hasEntry(x, ['c', 3], null, v => Math.abs(v));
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
[randomEntry]: https://github.com/nodef/extra-map/wiki/randomEntry
[entries]: https://github.com/nodef/extra-map/wiki/entries
