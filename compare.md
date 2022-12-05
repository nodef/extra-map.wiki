Compare two maps.

> Similar: [compare], [isEqual].

<br>

```javascript
function compare(x, y, fc, fm)
// x:  a map
// y:  another map
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2]]);
var y = new Map([['a', 1], ['b', 2], ['c', 3]]);
map.compare(x, y);
// → -1

var y = new Map([['a', 1], ['b', 2]]);
map.compare(x, y);
// → 0

var y = new Map([['a', 1], ['b', -2]]);
map.compare(x, y);
// → 1

map.compare(x, y, (a, b) => Math.abs(a) - Math.abs(b));
// → 0

map.compare(x, y, null, v => Math.abs(v));
// → 0
```

<br>
<br>


## References

- [String.prototype.localeCompare: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/localeCompare)
- [string::compare: cplusplus](http://www.cplusplus.com/reference/string/string/compare/)
- [String.Compare: .NET](https://docs.microsoft.com/en-us/dotnet/api/system.string.compare?view=netframework-4.8)


[compare]: https://github.com/nodef/extra-map/wiki/compare
[isEqual]: https://github.com/nodef/extra-map/wiki/isEqual
