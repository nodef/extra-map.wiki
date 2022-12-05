Find largest entry.

> Alternatives: [max], [maxEntry].<br>
> Similar: [min], [max], [range].

<br>

```javascript
function maxEntry(x, fc, fm)
// x:  a map
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2], ['c', -3], ['d', -4]]);
map.maxEntry(x);
// → [ 'b', 2 ]

map.maxEntry(x, (a, b) => Math.abs(a) - Math.abs(b));
// → [ 'd', -4 ]

map.maxEntry(x, null, v => Math.abs(v));
// → [ 'd', -4 ]
```

<br>
<br>


## References

- [Math.max: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/max)
- [Array.max: sugarjs](https://sugarjs.com/docs/#/Array/max)


[min]: https://github.com/nodef/extra-map/wiki/min
[max]: https://github.com/nodef/extra-map/wiki/max
[range]: https://github.com/nodef/extra-map/wiki/range
[maxEntry]: https://github.com/nodef/extra-map/wiki/maxEntry
