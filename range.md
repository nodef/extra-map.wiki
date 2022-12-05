Find smallest and largest values.

> Alternatives: [range], [rangeEntries].<br>
> Similar: [min], [max], [range].

<br>

```javascript
function range(x, fc, fm)
// x:  a map
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2], ['c', -3], ['d', -4]]);
map.range(x);
// → [ -4, 2 ]

map.range(x, (a, b) => Math.abs(a) - Math.abs(b));
// → [ 1, -4 ]

map.range(x, null, v => Math.abs(v));
// → [ 1, -4 ]
```

<br>
<br>


## References

- [range: MATLAB](https://www.mathworks.com/help/stats/range.html)


[min]: https://github.com/nodef/extra-map/wiki/min
[max]: https://github.com/nodef/extra-map/wiki/max
[range]: https://github.com/nodef/extra-map/wiki/range
[rangeEntries]: https://github.com/nodef/extra-map/wiki/rangeEntries
