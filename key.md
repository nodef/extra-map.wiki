Picks an arbitrary key.
[:package:](https://www.npmjs.com/package/@extra-map/key)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-map)
[:running:](https://npm.runkit.com/@extra-map/key)
[:vhs:](https://asciinema.org/a/339028)
[:moon:](https://www.npmjs.com/package/@extra-map/key.min)
[:scroll:](https://unpkg.com/@extra-map/key/)
[:newspaper:](https://nodef.github.io/extra-map/)
[:blue_book:](https://github.com/nodef/extra-map/wiki/)

> Similar: [key], [keys], [has].

<br>

```javascript
map.key(x, [r]);
// x: a map
// r: random seed 0->1
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 1], ["b", 2], ["c", 3]]);
map.key(x);
// "c"

map.key(x, 0.5);
// "b"
```

<br>
<br>


## References

- [Array.sample: sugarjs](https://sugarjs.com/docs/#/Array/sample)

[key]: https://github.com/nodef/extra-map/wiki/key
[keys]: https://github.com/nodef/extra-map/wiki/keys
[has]: https://github.com/nodef/extra-map/wiki/has
