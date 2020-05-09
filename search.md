Searches a value. [:running:] [:vhs:] [:package:] [:moon:]

```javascript
map.search(x, v, [fn]);
// x:  a map
// v:  search value
// fn: compare function (a, b)
// --> key of value
```

```javascript
const map = require('extra-map');

var x = new Map([['A', 1], ['B', 2], ['C', 3]]);
map.search(x, 3);
// 'C'

map.search(x, 3, (a, b) => a % 2 - b % 2);
// 'A'
```

[:running:]: https://npm.runkit.com/@extra-map/search
[:vhs:]: https://asciinema.org/a/493vCq75ugp9ZbtBaiQ7tqJX2
[:package:]: https://www.npmjs.com/package/@extra-map/search
[:moon:]: https://www.npmjs.com/package/@extra-map/search.min
