Checks if two maps are equal.
[:package:](https://www.npmjs.com/package/@extra-map/is-equal)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-map)
[:running:](https://npm.runkit.com/@extra-map/is-equal)
[:vhs:](https://asciinema.org/a/339023)
[:moon:](https://www.npmjs.com/package/@extra-map/is-equal.min)
[:scroll:](https://unpkg.com/@extra-map/is-equal/)
[:newspaper:](https://nodef.github.io/extra-map/)
[:blue_book:](https://github.com/nodef/extra-map/wiki/)

> Similar: [compare], [isEqual].

<br>

```javascript
map.isEqual(x, y, [fc], [fm]);
// x:  a map
// y:  another map
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 1], ["b", 2]]);
var y = new Map([["a", 1], ["b", 2]]);
map.isEqual(x, y);
// true

var y = new Map([["a", 11], ["b", 12]]);
map.isEqual(x, y);
// false

map.isEqual(x, y, (a, b) => (a % 10) - (b % 10));
// true

map.isEqual(x, y, null, v => v % 10);
// true
```

<br>
<br>


## References

- [Array.isEqual: sugarjs](https://sugarjs.com/docs/#/Array/isEqual)
- [is-arrays-equal: @teaegg](https://www.npmjs.com/package/is-arrays-equal)
- [shallow-equal: @moroshko](https://www.npmjs.com/package/shallow-equal)

[compare]: https://github.com/nodef/extra-map/wiki/compare
[isEqual]: https://github.com/nodef/extra-map/wiki/isEqual
