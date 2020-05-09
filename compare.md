Compares two maps. [:running:] [:vhs:] [:package:] [:moon:]

```javascript
map.compare(x, y, [fn]);
// x:  a map
// y:  another map
// fn: compare function (a, b)
// --> x<y: -1, x=y: 0, x>y: 1
```

```javascript
const map = require('extra-map');

var x = new Map([['A', 1], ['B', 2]]);
map.compare(x, new Map([['A', 1], ['B', 2], ['C', 3]]));
// -1

map.compare(x, new Map([['A', 1], ['B', 2]]));
// 0

map.compare(x, new Map([['A', 1], ['B', -2]]));
// 1

map.compare(x, new Map([['A', 1], ['B', -2]]),
  (a, b) => Math.abs(a) - Math.abs(b));
// 0
```

### references

- [String.prototype.localeCompare(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/localeCompare)
- [string::compare: cplusplus](http://www.cplusplus.com/reference/string/string/compare/)
- [String.Compare: .NET](https://docs.microsoft.com/en-us/dotnet/api/system.string.compare?view=netframework-4.8)

[:running:]: https://npm.runkit.com/@extra-map/compare
[:vhs:]: https://asciinema.org/a/5D65OLTmvwTUIPEqYEDy6MbQ8
[:package:]: https://www.npmjs.com/package/@extra-map/compare
[:moon:]: https://www.npmjs.com/package/@extra-map/compare.min
