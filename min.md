Finds smallest entry.
[:package:](https://www.npmjs.com/package/@extra-map/min)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-map)
[:running:](https://npm.runkit.com/@extra-map/min)
[:vhs:](https://asciinema.org/a/339034)
[:moon:](https://www.npmjs.com/package/@extra-map/min.min)
[:scroll:](https://unpkg.com/@extra-map/min/)
[:newspaper:](https://nodef.github.io/extra-map/)
[:blue_book:](https://github.com/nodef/extra-map/wiki/)

> Similar: [min], [max], [range].

<br>

```javascript
map.min(x, [fc], [fm]);
// x:  a map
// fc: compare function (a, b)
// fm: map function (v, k, x)
// → [key, value]
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 1], ["b", 2], ["c", -3], ["d", -4]]);
map.min(x);
// [ "d", -4 ]

map.min(x, (a, b) => Math.abs(a) - Math.abs(b));
// [ "a", 1 ]

map.min(x, null, v => Math.abs(v));
// [ "a", 1 ]
```

<br>
<br>


## References

- [Math.min: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/min)
- [Array.min: sugarjs](https://sugarjs.com/docs/#/Array/min)

[min]: https://github.com/nodef/extra-map/wiki/min
[max]: https://github.com/nodef/extra-map/wiki/max
[range]: https://github.com/nodef/extra-map/wiki/range
