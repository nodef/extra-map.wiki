Removes first entry.
[:package:](https://www.npmjs.com/package/@extra-map/shift)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-map)
[:running:](https://npm.runkit.com/@extra-map/shift)
[:vhs:](https://asciinema.org/a/339054)
[:moon:](https://www.npmjs.com/package/@extra-map/shift.min)
[:scroll:](https://unpkg.com/@extra-map/shift/)
[:newspaper:](https://nodef.github.io/extra-map/)
[:blue_book:](https://github.com/nodef/extra-map/wiki/)

> Alternatives: [shift], [shift$].

<br>

```javascript
map.shift(x);
// x: a map
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 1], ["b", 2], ["c", 3]]);
map.shift(x);
// Map(2) { "b" => 2, "c" => 3 }

var x = new Map([["a", 1], ["b", 2], ["c", 3], ["d", 4]]);
map.shift(x);
// Map(3) { "b" => 2, "c" => 3, "d" => 4 }
```

<br>
<br>


## References

- [Array.prototype.shift: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/shift)
- [immutable-iterable-prototype: @azu](https://github.com/azu/immutable-iterable-prototype)

[shift]: https://github.com/nodef/extra-map/wiki/shift
[shift$]: https://github.com/nodef/extra-map/wiki/shift$
