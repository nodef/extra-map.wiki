Removes first entry. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [shift], [shift$].

<br>

```javascript
map.shift$(x);
// x: a map (updated)
// --> x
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

[:running:]: https://npm.runkit.com/@extra-map/shift-update
[:package:]: https://www.npmjs.com/package/@extra-map/shift-update
[:moon:]: https://www.npmjs.com/package/@extra-map/shift-update.min
[:ledger:]: https://unpkg.com/@extra-map/shift-update/
[shift]: https://github.com/nodef/extra-map/wiki/shift
[shift$]: https://github.com/nodef/extra-map/wiki/shift$
[:vhs:]: https://asciinema.org/a/339053
