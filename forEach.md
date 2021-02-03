Calls a function for each value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

<br>

```javascript
map.forEach(x, fc);
// x:  a map
// fc: called function (v, k, x)
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 1], ["b", 2], ["c", -3], ["d", -4]]);
map.forEach(x, v => console.log(v));
// 1
// 2
// -3
// -4
```

<br>
<br>


## References

- [Array.prototype.forEach: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/forEach)
- [array_walk: PHP](https://www.php.net/manual/en/function.array-walk.php)
- [Array.forEach: sugarjs](https://sugarjs.com/docs/#/ES5/Array/forEach)
- [foreach: @manuelstofer](https://www.npmjs.com/package/foreach)

[:running:]: https://npm.runkit.com/@extra-map/for-each
[:package:]: https://www.npmjs.com/package/@extra-map/for-each
[:moon:]: https://www.npmjs.com/package/@extra-map/for-each.min
[:ledger:]: https://unpkg.com/@extra-map/for-each/
[:vhs:]: https://asciinema.org/a/339011
