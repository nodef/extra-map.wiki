Checks if any value satisfies a test.
[:package:](https://www.npmjs.com/package/@extra-map/some)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-map)
[:running:](https://npm.runkit.com/@extra-map/some)
[:vhs:](https://asciinema.org/a/339056)
[:moon:](https://www.npmjs.com/package/@extra-map/some.min)
[:scroll:](https://unpkg.com/@extra-map/some/)
[:newspaper:](https://nodef.github.io/extra-map/)
[:blue_book:](https://github.com/nodef/extra-map/wiki/)

> Similar: [some], [every].

<br>

```javascript
map.some(x, ft);
// x:  a map
// ft: test function (v, k, x)
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 1], ["b", 2], ["c", -3], ["d", -4]]);
map.some(x, v => v > 10);
// false

map.some(x, v => v < 0);
// true
```

<br>
<br>


## References

- [Array.prototype.some: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/some)
- [any: Python](https://docs.python.org/3/library/functions.html#any)
- [Array.some: sugarjs](https://sugarjs.com/docs/#/Array/some)

[some]: https://github.com/nodef/extra-map/wiki/some
[every]: https://github.com/nodef/extra-map/wiki/every
