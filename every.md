Checks if all values satisfy a test.
[:package:](https://www.npmjs.com/package/@extra-map/every)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-map)
[:running:](https://npm.runkit.com/@extra-map/every)
[:vhs:](https://asciinema.org/a/339000)
[:moon:](https://www.npmjs.com/package/@extra-map/every.min)
[:scroll:](https://unpkg.com/@extra-map/every/)
[:newspaper:](https://nodef.github.io/extra-map/)
[:blue_book:](https://github.com/nodef/extra-map/wiki/)

> Similar: [some], [every].

<br>

```javascript
map.every(x, ft);
// x:  a map
// ft: test function (v, k, x)
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 1], ["b", 2], ["c", -3], ["d", -4]]);
map.every(x, v => v > 0);
// false

map.every(x, v => v > -10);
// true
```

<br>
<br>


## References

- [Array.prototype.every: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/every)
- [all: Python](https://docs.python.org/3/library/functions.html#all)
- [Array.every: sugarjs](https://sugarjs.com/docs/#/Array/every)
- [Array.none: sugarjs](https://sugarjs.com/docs/#/Array/none)

[some]: https://github.com/nodef/extra-map/wiki/some
[every]: https://github.com/nodef/extra-map/wiki/every
