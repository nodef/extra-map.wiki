Removes first entry.
[:package:](https://www.npmjs.com/package/@extra-map/shift-update)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-map)
[:running:](https://npm.runkit.com/@extra-map/shift-update)
[:vhs:](undefined)
[:moon:](https://www.npmjs.com/package/@extra-map/shift-update.min)
[:scroll:](https://unpkg.com/@extra-map/shift-update/)
[:newspaper:](https://nodef.github.io/extra-map/)
[:blue_book:](https://github.com/nodef/extra-map/wiki/)

> Alternatives: [shift], [shift$].

<br>

```javascript
map.shift$(x);
// x: a map (updated)
// → x
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 1], ["b", 2], ["c", 3]]);
map.shift$(x);
// Map(2) { "b" => 2, "c" => 3 }

x;
// Map(2) { "b" => 2, "c" => 3 }

map.shift$(x);
// Map(1) { "c" => 3 }
```

<br>
<br>


## References

- [Array.prototype.shift: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/shift)
- [immutable-iterable-prototype: @azu](https://github.com/azu/immutable-iterable-prototype)

[shift]: https://github.com/nodef/extra-map/wiki/shift
[shift$]: https://github.com/nodef/extra-map/wiki/shift$
