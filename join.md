Joins entries together.
[:package:](https://www.npmjs.com/package/@extra-map/join)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-map)
[:running:](https://npm.runkit.com/@extra-map/join)
[:vhs:](https://asciinema.org/a/340126)
[:moon:](https://www.npmjs.com/package/@extra-map/join.min)
[:scroll:](https://unpkg.com/@extra-map/join/)
[:newspaper:](https://nodef.github.io/extra-map/)
[:blue_book:](https://github.com/nodef/extra-map/wiki/)

<br>

```javascript
map.join(x, [sep], [asc]);
// x:   a map
// sep: separator (,)
// asc: associator (=)
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 1], ["b", 2], ["c", 3]]);
map.join(x);
// "a=1,b=2,c=3"

map.join(x, ", ", " => ");
// "a => 1, b => 2, c => 3"
```

<br>
<br>


## References

- [Array.prototype.join: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/join)
