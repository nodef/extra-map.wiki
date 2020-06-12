Compares two objects. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [compare], [isEqual].

```javascript
object.compare(x, y, [fc], [fm]);
// x:  an object
// y:  another object
// fc: compare function (a, b)
// fm: map function (v, k, x)
// --> x=y: 0, otherwise: -ve/+ve
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2};
var y = {a: 1, b: 2, c: 3};
object.compare(x, y);
// -1

var y = {a: 1, b: 2};
object.compare(x, y);
// 0

var y = {a: 1, b: -2};
object.compare(x, y);
// 1

object.compare(x, y, (a, b) => Math.abs(a) - Math.abs(b));
// 0

object.compare(x, y, null, v => Math.abs(v));
// 0
```

### references

- [String.prototype.localeCompare: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/localeCompare)
- [string::compare: cplusplus](http://www.cplusplus.com/reference/string/string/compare/)
- [String.Compare: .NET](https://docs.microsoft.com/en-us/dotnet/api/system.string.compare?view=netframework-4.8)

[:running:]: https://npm.runkit.com/@extra-object/compare
[:package:]: https://www.npmjs.com/package/@extra-object/compare
[:moon:]: https://www.npmjs.com/package/@extra-object/compare.min
[:ledger:]: https://unpkg.com/@extra-object/compare/
[compare]: https://github.com/nodef/extra-object/wiki/compare
[isEqual]: https://github.com/nodef/extra-object/wiki/isEqual
[:vhs:]: https://asciinema.org/a/338714
