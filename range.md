Finds smallest and largest entries.
[:package:](https://www.npmjs.com/package/@extra-map/range)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-map)
[:running:](https://npm.runkit.com/@extra-map/range)
[:vhs:](https://asciinema.org/a/339037)
[:moon:](https://www.npmjs.com/package/@extra-map/range.min)
[:scroll:](https://unpkg.com/@extra-map/range/)
[:newspaper:](https://nodef.github.io/extra-map/)
[:blue_book:](https://github.com/nodef/extra-map/wiki/)

> Similar: [min], [max], [range].

<br>

```javascript
map.range(x, [fc], [fm]);
// x:  a map
// fc: compare function (a, b)
// fm: map function (v, k, x)
// → [smallest, largest]
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 1], ["b", 2], ["c", -3], ["d", -4]]);
map.range(x);
// [ [ "d", -4 ], [ "b", 2 ] ]

map.range(x, (a, b) => Math.abs(a) - Math.abs(b));
// [ [ "a", 1 ], [ "d", -4 ] ]

map.range(x, null, v => Math.abs(v));
// [ [ "a", 1 ], [ "d", -4 ] ]
```

<br>
<br>


## References

- [range: MATLAB](https://www.mathworks.com/help/stats/range.html)

[min]: https://github.com/nodef/extra-map/wiki/min
[max]: https://github.com/nodef/extra-map/wiki/max
[range]: https://github.com/nodef/extra-map/wiki/range
