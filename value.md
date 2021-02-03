Picks an arbitrary value.
[:package:](https://www.npmjs.com/package/@extra-map/value)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-map)
[:running:](https://npm.runkit.com/@extra-map/value)
[:vhs:](https://asciinema.org/a/339068)
[:moon:](https://www.npmjs.com/package/@extra-map/value.min)
[:scroll:](https://unpkg.com/@extra-map/value/)
[:newspaper:](https://nodef.github.io/extra-map/)
[:blue_book:](https://github.com/nodef/extra-map/wiki/)

> Similar: [value], [values], [hasValue].

<br>

```javascript
map.value(x, [r]);
// x: a map
// r: random seed 0->1
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 1], ["b", 2], ["c", 3]]);
map.value(x);
// 3

map.value(x, 0.5);
// 2
```

<br>
<br>


## References

- [Array.sample: sugarjs](https://sugarjs.com/docs/#/Array/sample)

[value]: https://github.com/nodef/extra-map/wiki/value
[values]: https://github.com/nodef/extra-map/wiki/values
[hasValue]: https://github.com/nodef/extra-map/wiki/hasValue
